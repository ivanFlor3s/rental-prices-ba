# Architecture Design Document: Hybrid Postgres/Mongo & Next.js Direct Access

This document defines the target architecture for **Buenos Aires Rental Prices**, following a **CQRS (Command Query Responsibility Segregation)** approach:

- **Python CLI (`rental-prices-ba`)**: Dedicated exclusively to scraping, raw relational persistence, and offline statistical processing with **Pandas**.
- **PostgreSQL (Write / Source-of-Truth Store)**: Stores normalized, deduplicated listings (`rent` and `sale`) and neighborhood relations.
- **MongoDB (Read / Analytical Store)**: Stores pre-calculated, chart-ready JSON documents and weekly historical snapshots produced by Pandas.
- **Next.js App Router (Presentation Layer)**: Connects **directly to MongoDB** from Server Components using read-only credentials—eliminating the need to maintain a separate Python HTTP API.

---

## 1. System Architecture Blueprint

```mermaid
flowchart LR
    subgraph Python Worker ["Python ETL & Analytics (CLI / Cron)"]
        Scrapers["Scrapers (ZonaProp, etc.)"]
        Orchestrator["ScrappingOrchestrator"]
        Pandas["Pandas Metrics Engine"]
        Scrapers --> Orchestrator
    end

    subgraph Storage ["Hybrid Data Layer"]
        Postgres[("PostgreSQL\n(Raw Listings)")]
        Mongo[("MongoDB\n(Pre-calculated Metrics)")]
    end

    subgraph Frontend ["Next.js Application (App Router)"]
        RSC["React Server Components\n(Direct Mongo Driver)"]
        UI["Interactive Charts & Dashboards"]
        RSC --> UI
    end

    Orchestrator -->|"1. Upsert listings (rent/sale)"| Postgres
    Postgres -->|"2. Load active & historical rows"| Pandas
    Pandas -->|"3. Upsert snapshots & weekly history"| Mongo
    Mongo -->|"4. Low-latency document reads"| RSC
```

### Architectural Decisions

| Decision | Choice | Rationale |
| :--- | :--- | :--- |
| **Raw Data Store** | **PostgreSQL** | Relational integrity (`departments` -> `neighborhoods`), check constraints (`currency`, `operation`, `property_type`), and URL deduplication. |
| **Metrics Store** | **MongoDB** | Nested analytical outputs (histograms, percentiles, room breakdowns) map naturally to BSON documents without rigid schema migrations. |
| **Analytics Engine** | **Pandas (Batch)** | Offline vectorized statistics (quantiles, outlier filtering, price per m², currency segmentation) keep heavy compute off the request path. |
| **Execution Trigger** | **CLI Flag + Optional Post-Scrape Hook** | Supports standalone runs (`python main.py --compute-metrics`) as well as chaining directly after scraping (`python main.py --with-metrics`). |
| **Historical Granularity** | **Weekly Snapshots** | Idempotent upserts keyed by ISO week (`YYYY-Www`) per `(neighborhood_id, operation)` balance trend resolution with storage efficiency. |
| **Frontend Data Access** | **Direct MongoDB Access** | Next.js Server Components query MongoDB directly via the official Node.js driver—fewer moving parts, lower latency, and aligned with a CLI-only Python worker. |

---

## 2. MongoDB Read-Model Design

Because Next.js reads directly from MongoDB, collections are modeled around **UI views** so each page requires only 1–2 indexed document lookups.

### Collection A: `neighborhood_analytics`
Stores the latest snapshot document per `(neighborhood_id, operation)`, indexed on `{ slug: 1, operation: 1 }`.

```json
{
  "_id": "palermo_rent",
  "neighborhood_id": 12,
  "neighborhood_name": "Palermo",
  "slug": "palermo",
  "operation": "rent",
  "updated_at": "2026-12-08T06:00:00Z",
  "sample_size": 418,
  "metrics_by_currency": {
    "ARS": {
      "count": 290,
      "mean_price": 685000,
      "median_price": 620000,
      "p25_price": 510000,
      "p75_price": 820000,
      "median_expenses": 115000,
      "median_price_per_m2": 13800
    },
    "USD": {
      "count": 128,
      "mean_price": 950,
      "median_price": 850,
      "p25_price": 680,
      "p75_price": 1200,
      "median_price_per_m2": 16.4
    }
  },
  "by_rooms": [
    { "rooms": 1, "count": 95, "median_ars": 460000, "median_usd": 600 },
    { "rooms": 2, "count": 180, "median_ars": 630000, "median_usd": 820 },
    { "rooms": 3, "count": 102, "median_ars": 920000, "median_usd": 1250 }
  ],
  "price_histogram_ars": [
    { "bucket": "300k-450k", "count": 42 },
    { "bucket": "450k-600k", "count": 98 },
    { "bucket": "600k-750k", "count": 84 }
  ]
}
```

### Collection B: `city_summary`
Global CABA rankings and aggregate KPIs per `operation` (`rent` or `sale`), powering the landing page and neighborhood comparison tables in a single query (`_id: "caba_rent"`, `_id: "caba_sale"`).

### Collection C: `metrics_history`
Weekly time-series snapshots per `(neighborhood_id, operation, iso_week)` for historical trend charts:
- **Document ID / Unique Index**: `{ neighborhood_id: 1, operation: 1, iso_week: 1 }` (e.g., `iso_week: "2026-W50"`, `week_start: "2026-12-07"`).
- **Idempotency**: Re-running `--compute-metrics` multiple times within the same week updates the current week's snapshot cleanly without creating duplicate points.

---

## 3. Pandas Pipeline Integration (`rental-prices-ba`)

The analytics job integrates into the existing Domain-Driven Design layout of this repository:

- **Domain (`src/domain/entities/`)**: Typed schemas/dataclasses for analytical summaries (`NeighborhoodAnalytics`, `CitySummary`, `WeeklyMetricsSnapshot`).
- **Application (`src/application/use_cases/compute_metrics.py`)**:
  1. Loads active listings (`is_active = True`) joined with `neighborhoods` from PostgreSQL into a Pandas DataFrame.
  2. Cleans scraping anomalies (e.g., filtering `surface_total >= 15` and trimming top/bottom 1–2% price outliers per `(operation, currency_price)`).
  3. Computes summary statistics, room-count breakdowns, and price histograms.
  4. Persists latest snapshots and the current ISO week's historical record to MongoDB.
- **Infrastructure (`src/infrastructure/mongo/`)**: `pymongo` client configuration and repository handling bulk idempotent upserts (`UpdateOne(..., upsert=True)`).
- **CLI Entrypoint (`main.py`)**:
  - `python main.py --compute-metrics`: Runs only the Pandas -> MongoDB aggregation pipeline (optionally filtered by `--operation rent|sale|both`).
  - `python main.py --with-metrics`: Runs the scraping process and automatically triggers `--compute-metrics` upon completion.

> [!TIP]
> **Outlier Cleaning in Pandas**: Real-estate listings frequently contain placeholder prices (`1 ARS`, `999999999 ARS`, or swapped `ARS`/`USD` labels) and typos in `surface_total` (`0 m²` or `5000 m²`). Filtering realistic surface bounds and trimming extreme percentiles in Pandas before computing means and histograms keeps dashboard charts accurate.

---

## 4. Next.js Direct MongoDB Access Guidelines

When connecting Next.js directly to MongoDB, follow these practices for security and performance:

1. **Server-Only Execution**:
   - Place the MongoDB client module under `lib/mongodb.ts` guarded with `import "server-only"` so credentials and driver code never enter client bundles.
   - Query MongoDB inside **React Server Components** (or Route Handlers when client-side dynamic queries are needed).
2. **Connection Pooling Singleton**:
   - Reuse a module-scoped `MongoClient` promise across hot-reloads in development and warm serverless invocations in production to prevent exhausting MongoDB connections.
3. **Read-Only Database Credentials**:
   - Provision a dedicated MongoDB user for Next.js granted **only `read` permissions** on the analytics database. Only the Python worker holds `readWrite` credentials.
4. **Caching & Revalidation**:
   - Since metrics update in batches, Next.js routes can use Incremental Static Regeneration (`export const revalidate = 3600`) or tag-based revalidation (`revalidateTag('metrics')`) for near-zero database overhead.

# Design: Private Vertical Search Engine

## System Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                    CLIENT (Browser/React)                          │
├────────────────────────────────────────────────────────────────────┤
│  • Search UI: Form, filters, result cards                         │
│  • Thread view: Grouped posts, summaries                        │
│  • Vertical selector (future)                                  │
└──────────────────────────┬─────────────────────────────────────────┘
                         │ HTTP/1.1 + JSON
                         ▼
┌────────────────────────────────────────────────────────────────────┐
│                    SEARCH API (Go/Fiber)                           │
├────────────────────────────────────────────────────────────────────┤
│  POST /search                                                    │
│  GET  /health                                                    │
│  POST /reprocess (admin)                                         │
│  POST /ingest (internal)                                         │
└──────────────────────────┬─────────────────────────────────────────┘
                         │ gRPC / REST
                         ▼
┌────────────────────────────────────────────────────────────────────┐
│                    TYPESENSE (ARM64)                               │
├────────────────────────────────────────────────────────────────────┤
│  Collection: truck_documents                                     │
│  Schema: [See spec.md for details]                              │
│  Stores: 500k documents, searchable                             │
└──────────────────────────┬─────────────────────────────────────────┘
                         │ gRPC (port 8108)
                         ▼
┌────────────────────────────────────────────────────────────────────┐
│              PROCESSING PIPELINE (Go)                             │
├────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐      ┌──────────────┐      ┌─────────────────┐│
│  │  Normalizer  │─────▶│  Enricher    │─────▶│ Typesense Writer ││
│  └──────────────┘      └──────────────┘      └─────────────────┘│
│  • Clean HTML        • Extract        • Batch inserts            │
│  Extract text        • Years          • Update existing          │
│                      • Entities       • Error handling           │
└──────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────────────────┐
│              SQLITE (Raw Snapshots)                               │
├────────────────────────────────────────────────────────────────────┤
│  Tables:                                                           │
│  • raw_snapshots (url, content, timestamp)                        │
│  • source_tracking (last_seen_id, crawl_state)                  │
│  • reprocessing_queue (jobs to re-enrich)                       │
│  • entity_dictionaries (configurable per vertical)              │
└──────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────────────────┐
│              COLLECTOR WORKERS (Go, Cron-Scheduled)               │
├────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────────┐            │
│  │   Reddit    │   │    RSS      │   │   HTML Crawler  │            │
│  │  Collector  │   │  Collector  │   │   (Polite)      │            │
│  └─────────────┘   └─────────────┘   └─────────────────┘            │
│  • API polling    • Feed parsing    • Thread list paginator      │
│  • OAuth refresh  • Incremental    • Post extraction            │
│  • Rate limit     • HTTP fetch      • robots.txt respect          │
└────────────────────────────────────────────────────────────────────┘
```

## Component Specifications

### 1. Reddit Collector
- Polls r/4thgenrams every 15 min
- Tracks last_seen_id in SQLite
- Stores raw JSON in SQLite
- Pushes to processing pipeline

### 2. RSS Collector
- Polls ramforumz.com Gen-4 index.rss every 30 min
- Extracts new threads
- Queues HTML crawler for full content extraction

### 3. HTML Crawler
- Politeness enforcement (robots.txt, 2s delay)
- Thread list pagination support
- Post extraction using CSS selectors (XenForo structure)
- Incremental updates by tracking last_post_number

### 4. Normalization & Enrichment
- Clean HTML (signatures, quotes, etc.)
- Dictionary-based entity extraction
- Simple regex-based year extraction
- Quality signal calculation (score, replies)

### 5. Typesense Storage
- BM25 full-text search
- Faceted filtering (source, vertical, year)
- In-place updates for reprocessing

### 6. Search API
- Simple REST interface (Fiber)
- Query enrichment (extract years from query)
- Proxy to Typesense with filter logic

## Data Flow
1. **Collector** fetches raw data → Stores in **SQLite**.
2. **Normalizer** cleans content → **Enricher** adds metadata.
3. **Typesense Writer** batches inserts into **Typesense**.
4. **Search API** provides results to the **Client**.

## Storage Strategy
- **Typesense**: Primary documents for search.
- **SQLite**: Raw snapshots (Source of Truth). Keep 2 versions per URL.

## Deployment
- **Local**: Docker Compose.
- **Production**: k3s on OrangePi 5 cluster.
- **Hardware**: ARM64 (aarch64) focus.

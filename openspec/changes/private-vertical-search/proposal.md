# Proposal: Private Vertical Search Engine

## Problem

Current search solutions for niche communities have several critical limitations:

1. **Google CSE is a black box** - No control over ranking algorithms, can't boost year-specific content
2. **No vertical focus** - Results include SEO spam, unrelated sites, and diluted expertise
3. **Year-agnostic** - Cannot prioritize or filter by model year applicability
4. **External dependency** - Reliant on Google's service availability and pricing
5. **No entity extraction** - Can't identify part numbers, trim levels, or brands in results
6. **Limited source control** - Cannot easily add/remove community sources
7. **No reprocessing capability** - If enrichment improves, must recrawl entire web

## Solution

Build a self-hosted, domain-specific vertical search engine that indexes curated forums and subreddits with specialized enrichment for automotive content.

## Scope and Vision

**Vertical: Automotive (Truck Modifications)**
- Focus on 4th generation Ram trucks (2013-2018, plus 2019+ Classic)
- Initial sources: 
  - Reddit: r/4thgenrams (primary)
  - Forums: ramforumz.com Gen-4 subforum (secondary)
- Content type: Forum threads, Reddit posts, technical discussions

**Core Features (MVP)**
- BM25-based full-text search over posts/comments
- Year-aware ranking and filtering
- Dictionary-based entity extraction (part numbers, brands, trims)
- Incremental updates from RSS and API feeds
- Raw snapshot storage for reprocessing
- REST API for search
- Simple web UI

**Out of Scope (Phase 2+)**
- Vector/semantic search (requires NPU investigation)
- LLM-powered thread summarization
- Complex React UI with all filters
- User authentication and personalization
- Advanced query parsing
- Multi-vertical support in UI (backend support included)

## Target Users

**Primary**: Myself - solving my own truck modification problems  
**Secondary**: Other 4th gen Ram owners as potential OSS users  
**Future**: Generalizable to other verticals (homelab, woodworking, etc.)

## Technical Approach

**Architecture**: Microservices-ready but monolith for MVP  
**Language**: Go (collectors, API, processing) - efficient for ARM64  
**Storage**: 
  - Typesense (primary documents, BM25 search)
  - SQLite (raw HTML/JSON snapshots for reprocessing)
**Deployment**: Docker Compose initially, k3s on OrangePi cluster later

**Key Technical Decisions**:
- Post-centric data model (each post/comment = one document)
- Collection per vertical (truck_documents, homelab_documents, etc.)
- Incremental updates via source tracking (never recrawl unnecessarily)
- Reprocessing pipeline (re-enrich existing data without recrawling)
- Polite crawling (respect robots.txt, rate limits, crawl delays)

## Success Criteria

**Functional**:
- Search latency: median <100ms, p95 <500ms
- Index size: 50k+ posts in first month
- Year detection: 90%+ accuracy on explicit year mentions
- Reprocessing: can re-enrich 10k documents in <1 hour

**Operational**:
- Uptime: 99% (daily cron monitoring)
- Crawl freshness: Reddit <15min lag, RSS <1hr lag
- Storage usage: <100GB after 6 months
- Zero data loss: raw snapshots backed up

**User Experience**:
- Search for "LED headlamp 2017" → top results mention 2017
- Click result → opens original post/comment directly
- Can filter by source (reddit vs forum)
- Year badges visible on each result

## Phased Delivery Plan

**Phase 1: Foundation (Weeks 1-2)**
- Project setup, Typesense collection, config system, basic API

**Phase 2: Reddit Integration (Weeks 2-3)**
- Reddit API collector for r/4thgenrams
- Incremental update tracking
- Basic entity extraction

**Phase 3: Forum Integration (Weeks 3-4)**
- RSS collector for ramforumz.com
- HTML crawler for historical posts
- Polite crawl implementation

**Phase 4: UI Polish (Week 4-5)**
- Simple search UI (HTML/JS)
- Query enrichment (extract years from query)
- Reprocessing framework

**Phase 5+: Enhancements (Weeks 5-8, optional)**
- Port existing React UI
- Vector search (NPU investigation required)
- Thread summarization
- Additional sources
- k3s deployment

## Long-Term Vision

This MVP establishes the pattern for building vertical search engines:

1. **Vertical-Agnostic Core**: The collector framework, processing pipeline, and search API can be reused for any topic
2. **Configuration-Driven**: New verticals added via YAML config (source definitions, entity dictionaries)
3. **Hardware-Agnostic**: Runs on Raspberry Pi, OrangePi, or cloud ARM64 instances
4. **Embeddable Search**: API-first design allows integration into existing tools

Potential future verticals:
- Homelab (server hardware, TrueNAS, Proxmox communities)
- Woodworking (tool reviews, project plans, technique discussions)
- Electronics (STM32, Arduino, KiCad design discussions)
- Software (niche libraries, framework-specific issues)

## Differentiation

Why not just use existing solutions?

- **SearXNG**: Meta-search, no content ownership, no enrichment
- **YaCy**: P2P, focus on broad web, not vertical communities
- **MeiliSearch/Typesense standalone**: No built-in crawling/collector framework
- **Common Crawl**: Too broad, no community focus

This solution: **Purpose-built for community content with domain-specific enrichment**

## Risks and Mitigations

**Risk**: Reddit API rate limits (60 req/min, 1000 req/day)  
**Mitigation**: 
- Poll every 15 minutes, not real-time
- Use RSS where available
- Respect 429 responses with exponential backoff

**Risk**: Forum HTML structure changes break parser  
**Mitigation**:
- Store raw snapshots (can reparse when fixed)
- Use CSS selectors that are less likely to change
- Add monitoring for parse failures

**Risk**: Typesense corruption or data loss  
**Mitigation**:
- Raw snapshots in SQLite are source of truth
- Typesense export snapshots daily
- Can rebuild index from raw data in <24 hours

**Risk**: OrangePi storage fills up  
**Mitigation**:
- Keep only 2 versions per page
- Auto-delete raw snapshots older than 90 days
- Monitor disk usage via Prometheus alerts

**Risk**: NPU drivers don't work  
**Mitigation**:
- Design for CPU-only operation first
- Vector search is Phase 2, not MVP
- Can use cloud embeddings if needed

## Dependencies and Prerequisites

**External**:
- Reddit API OAuth application (free, need Reddit account)
- Typesense license (open source, self-hosted)

**Internal**:
- OrangePi 5 Ultra cluster (3 nodes, 500GB NVMe each)
- k3s installation (for Phase 3+)
- Docker installation (local development)

**Skills**:
- Go programming (need to learn - applicant has JS background)
- Typesense API
- HTML parsing with Go (goquery)
- Docker/Docker Compose
- Kubernetes basics (for Phase 3+)

## Project Structure

```
/private-vertical-search/
├── cmd/
│   ├── collector/          # Main collector binary
│   ├── api/               # Search API server
│   └── reprocessor/       # Reprocessing tool
├── pkg/
│   ├── reddit/            # Reddit API client
│   ├── crawler/           # HTML crawler
│   ├── rss/               # RSS feed parser
│   ├── enricher/          # Entity extraction
│   ├── typesense/         # Typesense client wrapper
│   └── config/            # Config loader
├── config/
│   └── verticals/
│       └── truck.yaml     # Truck vertical config
├── docker/
│   ├── docker-compose.yml # Local dev stack
│   └── Dockerfile.*       # Container builds
├── migrations/             # SQLite schema
├── web/                    # UI (React, later)
└── scripts/               # Helper scripts
```

## Open Source Potential

**MVP**: Private use, single user  
**Phase 2**: Could extract framework for OSS release  
**Key value**: "Build your own vertical search engine in minutes"

OSS considerations:
- Generalize vertical configs
- Document deployment on various hardware
- Provide example verticals
- Build community around collectors for different sources

## Conclusion

This MVP delivers a working vertical search engine for truck modifications that:

1. Solves my immediate problem (finding year-specific solutions)
2. Establishes pattern for future verticals
3. Runs on self-hosted hardware (no cloud dependencies)
4. Provides foundation for OSS project
5. Enables reprocessing and enrichment improvements without recrawling

The architecture is designed to scale from 50k to 5M+ documents on the same OrangePi hardware, with clear upgrade paths to vector search and advanced features.
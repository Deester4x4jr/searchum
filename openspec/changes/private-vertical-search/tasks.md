# Tasks: Private Vertical Search Engine

## Phase 0: Foundation
- [ ] Initialize Go module and project structure
- [ ] Set up Docker Compose (Typesense, SQLite)
- [ ] Create Typesense collection schema
- [ ] Implement configuration loader (YAML)
- [ ] Create Search API skeleton (Fiber)

## Phase 1: Reddit Integration
- [ ] Register Reddit API app
- [ ] Implement Reddit OAuth & Client (Go)
- [ ] Create SQLite tracking for r/4thgenrams
- [ ] Implement Reddit poller & normalizer
- [ ] Dictionary-based entity extraction

## Phase 2: Forum Integration
- [ ] Implement RSS parser for ramforumz.com
- [ ] Implement HTML crawler (thread list + posts)
- [ ] Add polite crawling (robots.txt, delay)
- [ ] Store raw snapshots in SQLite
- [ ] Incremental update logic for forums

## Phase 3: Search UI & Polish
- [ ] Build simple HTML search form
- [ ] Implement query enrichment (year extraction)
- [ ] Display results with year badges and source tags
- [ ] Implement reprocessing tool (SQLite -> Typesense)

## Phase 4: Production (Later)
- [ ] Port to React UI
- [ ] k3s deployment manifests
- [ ] NPU investigation for vector search
- [ ] Add more sub-forums and subreddits

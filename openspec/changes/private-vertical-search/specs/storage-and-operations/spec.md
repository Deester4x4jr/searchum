## ADDED Requirements

### Requirement: Raw Snapshot Storage
The system SHALL store the raw HTML or JSON content of every ingested post in a SQLite database.

#### Scenario: Save raw snapshot
- **WHEN** a new post is crawled from a forum
- **THEN** the full HTML content SHALL be saved to the `raw_snapshots` table with a timestamp

### Requirement: Normalized Search Index
The system SHALL store cleaned and enriched documents in a Typesense search index for fast retrieval.

#### Scenario: Index document
- **WHEN** a post has been cleaned and enriched
- **THEN** it SHALL be upserted into the Typesense collection associated with its vertical

### Requirement: Reprocessing Pipeline
The system SHALL support re-running the normalization and enrichment pipeline on existing raw snapshots.

#### Scenario: Re-enrich documents
- **WHEN** a new entity is added to the dictionary
- **THEN** the system SHALL allow re-reading raw snapshots from SQLite to update the search index with new tags

### Requirement: Vertical Isolation
The system SHALL maintain separate search indexes (collections) or logical partitions for different "verticals" (e.g., truck vs. homelab).

#### Scenario: Scoped search
- **WHEN** searching within the "truck" vertical
- **THEN** system SHALL only return results from the `truck_documents` collection

## ADDED Requirements

### Requirement: HTML Cleaning Pipeline
The system SHALL remove boilerplate, signatures, and navigation elements from crawled forum content.

#### Scenario: Strip signature
- **WHEN** a forum post containing a signature block is processed
- **THEN** the signature SHALL be removed from the searchable content while preserving the main message text

### Requirement: Year Detection
The system SHALL extract 4-digit years (e.g., 2013, 2017) and year ranges (e.g., 2013-2018) from post titles and content.

#### Scenario: Detect model year
- **WHEN** a post contains the text "my 2015 Laramie"
- **THEN** the system SHALL add `2015` to the `year_mentions` metadata field

### Requirement: Entity Extraction
The system SHALL identify specific automotive entities (trims, brands, part numbers) based on configurable dictionaries.

#### Scenario: Match brand entity
- **WHEN** a post mentions "Sylvania bulbs" and "Sylvania" is in the brand dictionary
- **THEN** system SHALL tag the document with the `brand: Sylvania` entity

### Requirement: Duplicate Detection
The system SHALL identify and skip duplicate content across different sources or crawls.

#### Scenario: Avoid duplicate post
- **WHEN** a post with an identical content hash to an existing document is ingested
- **THEN** system SHALL not create a new document in the search index

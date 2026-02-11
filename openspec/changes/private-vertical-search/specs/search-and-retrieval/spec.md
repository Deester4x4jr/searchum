## ADDED Requirements

### Requirement: BM25 Full-Text Search
The system SHALL provide a search interface that performs BM25-based full-text search over thread titles and post content.

#### Scenario: Search by keyword
- **WHEN** user enters "LED headlamps" in the search bar
- **THEN** system SHALL return results from both Reddit and forum sources containing "LED" and "headlamps" in the title or content

### Requirement: Year-Aware Ranking
The system SHALL allow users to specify a target model year, and results mentioning that year SHALL be boosted in the ranking.

#### Scenario: Boost by target year
- **WHEN** user searches for "headlamps" with target year "2017"
- **THEN** system SHALL display results mentioning "2017" higher than results with similar text relevance that do not mention "2017"

### Requirement: Search Filters
The system SHALL allow filtering search results by source (e.g., Reddit vs. Forum), year range, and post type (e.g., Original Post).

#### Scenario: Filter by source
- **WHEN** user selects "Reddit" source filter
- **THEN** system SHALL only display results from Reddit subreddits

### Requirement: Search API
The system SHALL expose a REST API endpoint `/api/search` that accepts search queries, filters, and pagination parameters.

#### Scenario: API search request
- **WHEN** a POST request is made to `/api/search` with JSON body `{"query": "oil change", "page": 1}`
- **THEN** system SHALL return a JSON response with a list of matching documents and total result count

### Requirement: Simple Search UI
The system SHALL provide a web-based user interface for entering search queries and viewing result cards.

#### Scenario: View result card
- **WHEN** a search result is displayed
- **THEN** the card SHALL show the title, a snippet of the content, the source domain, and a badge for the detected year

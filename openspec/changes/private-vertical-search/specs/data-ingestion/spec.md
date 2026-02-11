## ADDED Requirements

### Requirement: Reddit API Collector
The system SHALL collect posts and comments from specified subreddits using the Reddit API.

#### Scenario: Periodic Reddit polling
- **WHEN** the Reddit collector task runs
- **THEN** it SHALL fetch new posts from `r/4thgenrams` since the last recorded post ID

### Requirement: RSS Feed Collector
The system SHALL monitor forum RSS feeds to discover new threads.

#### Scenario: Forum RSS thread discovery
- **WHEN** a new item appears in the `ramforumz.com` RSS feed
- **THEN** system SHALL queue the thread URL for full content crawling

### Requirement: Polite HTML Crawler
The system SHALL crawl forum thread pages to extract full post content, adhering to `robots.txt` and rate limiting.

#### Scenario: Crawl thread content
- **WHEN** a thread URL is crawled
- **THEN** system SHALL extract the original post and all replies while maintaining a minimum 2-second delay between requests

### Requirement: Incremental Updates
The system SHALL track the state of ingested sources to avoid redundant crawling.

#### Scenario: Skip existing posts
- **WHEN** the crawler encounters a post ID already present in the source tracking database
- **THEN** it SHALL skip that post and proceed to the next one

### Requirement: Source Configuration
The system SHALL allow defining sources (subreddits, forum URLs, RSS feeds) via a configuration file.

#### Scenario: Load source from YAML
- **WHEN** the system starts
- **THEN** it SHALL load the list of target subreddits and forums from `config/verticals/truck.yaml`

# Concurrent Go Web Scraper

A fast, concurrent, domain-scoped web crawler and HTML content extractor built in Go. It recursively crawls internal pages of a target website up to a configurable concurrency and page limit, extracts structured metadata (headings, paragraphs, links, and images), and exports a sorted JSON report.

## Features

- **Concurrent Crawling:** Uses goroutines, a `sync.WaitGroup`, and a buffered channel semaphore (`concurrencyControl`) to bound simultaneous outbound HTTP requests.
- **Thread-Safe State Management:** Protects the shared visited-pages map with `sync.Mutex` to prevent duplicate crawls and data races.
- **Domain Scoping:** Restricts crawling strictly to the hostname of the starting base URL, ignoring external domains.
- **URL Normalization & Resolution:** Strips schemes to deduplicate URLs (`normalizeURL`) and resolves relative `href` and `src` paths against the page's base URL.
- **HTML Data Extraction (`goquery`):** Extracts the primary heading (`h1`, falling back to `h2`), the first paragraph (`main p`, falling back to `p`), all outgoing links, and all image URLs.
- **Structured JSON Reporting:** Sorts discovered pages lexicographically by normalized URL and writes formatted output to `report.json`.
- **Unit Tested:** Includes Go unit tests for URL normalization and HTML extraction logic.

## Project Structure

```text
.
├── main.go                 # CLI argument parsing, concurrent crawl engine, and HTTP fetcher
├── get_from_html.go        # HTML parsing with goquery (headings, paragraphs, links, images)
├── get_from_html_test.go   # Unit tests for HTML extraction functions
├── normalize_url.go        # URL normalization helper for deduplication
├── normalize_url_test.go   # Unit tests for URL normalization
├── json_report.go          # Deterministic sorted JSON report writer
├── go.mod
└── go.sum
```

## Getting Started

### Prerequisites

- Go 1.22+

### Build

```bash
git clone https://github.com/Nims001/bootdev-go-web-scraper.git
cd bootdev-go-web-scraper
go build -o crawler .
```

### Usage

```bash
./crawler <BASE_URL> [MAX_CONCURRENCY] [MAX_PAGES]
```

- `BASE_URL` (required): Starting URL to crawl (e.g., `https://example.com`).
- `MAX_CONCURRENCY` (optional, default `2`): Maximum number of concurrent HTTP requests.
- `MAX_PAGES` (optional, default `5`): Maximum number of unique internal pages to crawl.

**Example:**

```bash
./crawler https://example.com 4 20
```

When the crawl completes, the structured output is written to `report.json`:

```json
[
  {
    "url": "https://example.com",
    "heading": "Example Domain",
    "first_paragraph": "This domain is for use in illustrative examples...",
    "outgoing_links": ["https://example.com/about"],
    "image_urls": ["https://example.com/logo.png"]
  }
]
```

### Running Tests

```bash
go test -v ./...
```

## Tech Stack

- **Language:** Go (`net/http`, `net/url`, `sync`, `encoding/json`)
- **HTML Parsing:** `github.com/PuerkitoBio/goquery`

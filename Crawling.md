# Crawling and Scraping Process

Scrapix implements a sophisticated crawling and scraping system that supports multiple crawler types and scraping strategies. This document explains how the crawling process works and details the available scraping strategies.

## Crawling Process

### Crawler Types

Scrapix supports multiple crawler types to handle different website scenarios:

1. **Cheerio Crawler**: A fast and lightweight crawler for static HTML content. Best suited for server-rendered websites.
2. **Puppeteer Crawler**: For JavaScript-heavy websites that require browser rendering.
3. **Playwright Crawler**: (Coming soon) For cross-browser compatibility and additional features.

### How Crawling Works

1. **Initialization**:
   - The crawler starts with the URLs provided in `start_urls`
   - It creates a request queue with these initial URLs
   - Sets up the selected scraping strategy

2. **URL Processing**:
   - The crawler follows links within the same domain as the start URLs
   - It respects the following URL configurations:
     - `urls_to_exclude`: URLs to skip during crawling
     - `urls_to_index`: Specific URLs to index (overrides start_urls)
     - `urls_to_not_index`: URLs to skip during indexing

3. **Concurrency and Rate Limiting**:
   - `max_concurrency`: Controls the number of parallel crawling operations
   - `max_requests_per_minute`: Limits the rate of requests to prevent overloading

## Scraping Strategies

Scrapix offers five different scraping strategies, each designed for specific use cases:

### 1. Default Strategy

The default strategy creates blocks of content based on heading hierarchy.

Each block contains:
- Title from the page's heading structure (h1-h6)
- Paragraphs associated with each heading
- Meta information from the page
- URL of the page

Example output structure:
```json
{
    "h1": "Main Title",
    "h2": ["Section 1", "Section 2"],
    "h3": ["Subsection 1.1", "Subsection 2.1"],
    "p": ["Paragraph content...", "More content..."],
    "meta": {
        "description": "Page description",
        "og:image": "image-url"
    },
    "url": "https://example.com/page"
}
```

### 2. Docsearch Strategy

Optimized for documentation websites, this strategy creates granular content blocks that are ideal for documentation search. It's inspired by Algolia's DocSearch structure.

Features:
- Hierarchical content structure
- Anchor-based navigation
- Content level hierarchy tracking
- Automatic content relationship mapping

Example output structure:
```json
{
    "hierarchy": {
        "lvl0": "Main Section",
        "lvl1": "Subsection",
        "lvl2": "Topic",
        "lvl3": null,
        "lvl4": null,
        "lvl5": null
    },
    "content": "The actual content text...",
    "url": "https://docs.example.com/section/topic",
    "anchor": "#specific-heading",
    "type": "content"
}
```

### 3. Schema Strategy

Extracts structured data from pages using Schema.org markup (JSON-LD).

Features:
- Automatic Schema.org data extraction
- Type filtering with `schema_settings.only_type`
- Date conversion with `schema_settings.convert_dates`
- Support for both single items and @graph collections

Configuration options:

```json
{
    "schema_settings": {
        "only_type": "Product", // Extract only specific types
        "convert_dates": true // Convert ISO dates to timestamps
    }
}
```


### 4. Markdown Strategy

Converts HTML content to Markdown format while preserving structure and meaning.

Features:
- Clean Markdown conversion
- Metadata preservation
- HTML sanitization
- Support for complex content structures

The output includes:
- Converted Markdown content
- Original page metadata
- URL reference
- Page title

### 5. Custom Strategy

Allows for custom scraping patterns using CSS selectors defined in the configuration.

Configuration example:
```json
{
    "selectors": {
        "main_content": "main",
        "headings": "h1, h2, h3",
        "paragraphs": "p",
        "custom_field": ".custom-class"
    }
}
```

## Advanced Configuration

### Rate Limiting and Concurrency

Control crawler behavior with these settings:
```json
{
    "max_concurrency": 2, // Number of parallel requests
    "max_requests_per_minute": 60, // Rate limiting
    "batch_size": 1000 // Documents per batch when sending to Meilisearch
}
```
### URL Control

Fine-tune URL handling:
```json
{
    "start_urls": ["https://example.com"],
    "urls_to_exclude": ["https://example.com/skip/"],
    "urls_to_index": ["https://example.com/only-these/"],
    "urls_to_not_index": ["https://example.com/do-not-index/"]
}
```
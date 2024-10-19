# Scrapix

Scrapix is an advanced web scraping and crawling project designed to simplify the process of extracting and indexing data from websites. It was created to address the need for a flexible, efficient, and user-friendly tool that can handle various web scraping scenarios.

## Why Scrapix Exists

In the era of big data, extracting information from websites has become crucial for businesses, researchers, and developers. However, existing solutions often lack flexibility or require extensive programming knowledge. Scrapix aims to bridge this gap by providing:

1. A powerful yet easy-to-use web scraping framework
2. Support for multiple crawling strategies
3. Seamless integration with search engines for efficient data indexing

## Main Features

Scrapix offers a range of features that make it stand out:

### 1. Multiple Crawler Types

- **Puppeteer**: For JavaScript-heavy websites that require browser rendering
- **Cheerio**: For fast, lightweight scraping of static HTML content
- (Coming soon) **Playwright**: For cross-browser compatibility and additional features

### 2. Multiple Scraper Types

- **Default**: Extracts structured content from web pages, focusing on headings and paragraphs
- **Custom**: Allows user-defined scraping based on CSS selectors for flexible data extraction
- **Markdown**: Converts entire HTML content to Markdown format for easy readability
- **Schema**: Extracts structured data from JSON-LD schema markup on web pages
- **Docssearch**: Optimized for technical documentation sites, creating a detailed content hierarchy

### 3. Flexible Configuration

- JSON-based configuration files for easy setup and customization
- Support for various scraping patterns and strategies

### 4. Efficient Data Handling

- Integration with Meilisearch for fast and relevant search capabilities
- Customizable data processing and transformation

### 5. Versatile Deployment Options

- Can be run as a server for continuous operation
- Supports one-shot execution for single tasks
- Can be deployed as a background process
- Integrates with queue systems for distributed scraping tasks

### 6. Webhook Support

- Real-time notifications and status updates during the crawling process

Scrapix is continuously evolving to meet the changing needs of web scraping projects, making it a valuable tool for developers, data scientists, and businesses alike.

## Getting Started

You can start and deploy Scrapix in different ways. 

### As a CLI tool

Download the binary from the [releases page](https://github.com/scrapix-dev/scrapix/releases) and run it with the `-c` flag to specify the config or `-p` to specify the path of the config file.

```bash
npm run start -- -p /path/to/config.json
```

### As an API

Scrapix can be run as a server, providing a RESTful API for managing crawling tasks. Here's an overview of the available endpoints:

To run Scrapix as an API, you can use the following command:

```bash
npm run serve
```

1. **POST /crawl** or **POST /crawl/async**
   - Adds an asynchronous crawl task to the queue.
   - Request body: JSON configuration for the crawl task.
   - Response: "Crawling task queued"

2. **POST /crawl/sync**
   - Starts a synchronous crawl task.
   - Request body: JSON configuration for the crawl task.
   - Response: "Crawling finished" (after completion)


3. **POST /webhook**
   - Endpoint for receiving webhook notifications.
   - Request body: Webhook payload.
   - Response: "Webhook acknowledged"



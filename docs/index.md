# Getting Started

Welcome to **medhira-playwright-crawl** - An async, Playwright-powered web crawler.

## Installation

```sh
pip install medhira-playwright-crawl
```

## Quick Start

### Command Line

```sh
medhira-playwright-crawl https://example.com
```

### Python API

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(url="https://example.com")
    results = await crawl(seed)
    for page in results:
        print(f"URL: {page['url']}")
        print(f"Title: {page['title']}")

asyncio.run(main())
```

## Features

- **Async Crawling** - Uses Python asyncio for concurrent page crawling
- **Playwright-powered** - Leverages Playwright's browser automation
- **Enhanced deduplication** - Prevents revisiting same URLs
- **Link filtering** - Filters invalid and non-HTML resources
- **Screenshot capture** - Captures full-page and viewport screenshots
- **Zstandard compression** - Compresses screenshots for efficient storage

## Requirements

- Python 3.11+
- Playwright
- beautifulsoup4
- tldextract
- zstandard

## License

[MIT](./LICENSE)
# medhira-playwright-crawl

MEDHIRA - An async, Playwright-powered web crawler for crawling and scraping web pages with enhanced dedup and filtering.

![medhira](https://raw.githubusercontent.com/HELLOMEDHIRA/medhira/main/assets/medhira-logo.png)

**Engineering Intelligence Across Everything**

[![PyPI version](https://img.shields.io/pypi/v/medhira-playwright-crawl.svg)](https://pypi.org/project/medhira-playwright-crawl/)
[![PyPI downloads](https://img.shields.io/pypi/dm/medhira-playwright-crawl.svg)](https://pypi.org/project/medhira-playwright-crawl/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Installation

```sh
pip install medhira-playwright-crawl
```

## Features

- **Async Crawling** - Uses Python asyncio for concurrent page crawling
- **Playwright-powered** - Leverages Playwright's powerful browser automation
- **Enhanced deduplication** - Prevents revisiting same URLs
- **Link filtering** - Filters invalid and non-HTML resources
- **Screenshot capture** - Captures full-page and viewport screenshots
- **Zstandard compression** - Compresses screenshots for efficient storage
- **Token counting** - Estimates tokens for LLM processing
- **Word counting** - Counts words in page content

## Usage

### Command Line

```sh
medhira-playwright-crawl https://example.com
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| url | string | Required | Starting URL to crawl |
| --request-timeout | int | 30000 | Request timeout in ms |
| --max-tabs | int | 15 | Max concurrent tabs |
| --headless | bool | True | Run browser headless |
| --output | string | crawl_results.json | Output file |

### Python API

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(
        url="https://example.com",
        headless=True,
        request_timeout=30000,
        max_tabs=15
    )
    results = await crawl(seed)
    for page in results:
        print(f"URL: {page['url']}")
        print(f"Title: {page['title']}")
        print(f"Word Count: {page['word_count']}")

asyncio.run(main())
```

### Output

The crawler returns a list of dictionaries with:

| Key | Type | Description |
|-----|------|-------------|
| url | string | Page URL |
| title | string | Page title |
| description | string | Meta description |
| headings | list | H1-H3 headings |
| links | list | Links with text and URL |
| domain | string | Registered domain |
| tokens | int | Estimated tokens |
| word_count | int | Word count |
| raw_text | string | Extracted text |
| screenshots | list | Base64-encoded screenshots |

## Requirements

- Python 3.11+
- Playwright
- beautifulsoup4
- tldextract
- zstandard

## Contributing

Contribution are always welcome, no matter how large or small!

We want this community to be friendly and respectful to each other. Please follow it in all your interactions with the project.

Please feel free to drop us an email at [MEDHIRA](mailto:hello.medhira@gmail.com?subject=[GitHub])

## Sponsor & Support

To keep this library maintained and up-to-date please consider [sponsoring it on GitHub](https://github.com/sponsors/smuniharish). Or if you are looking for a private support or help in customizing the experience, then reach out to us on LinkedIn [https://www.linkedin.com/in/smuniharish](https://www.linkedin.com/in/smuniharish).

## License

[MIT](./LICENSE)

---

Made with love by [MEDHIRA](https://medhira.readthedocs.io/en/latest/)
# Examples

## Basic Crawl

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(url="https://example.com")
    results = await crawl(seed)
    for page in results:
        print(f"Title: {page['title']}")
        print(f"URL: {page['url']}")
        print(f"Word Count: {page['word_count']}")

asyncio.run(main())
```

## With Custom Options

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(
        url="https://example.com",
        headless=True,
        request_timeout=60000,
        max_tabs=10
    )
    results = await crawl(seed)
    for page in results:
        print(page['url'])

asyncio.run(main())
```

## Multiple Seeds

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl_multiple

async def main():
    seeds = [
        Seed(url="https://example1.com"),
        Seed(url="https://example2.com"))
    ]
    results = await crawl_multiple(seeds)
    print(f"Total pages: {len(results)}")

asyncio.run(main())
```

## Process Results

```python
import asyncio
import json
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(url="https://example.com")
    results = await crawl(seed)

    # Save to JSON
    with open("results.json", "w") as f:
        json.dump(results, f, indent=2)

    # Process each page
    for page in results:
        print(f"Title: {page['title']}")
        print(f"Description: {page['description']}")
        print(f"Screenshot count: {len(page['screenshots'])}")

asyncio.run(main())
```

## Extract Specific Data

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(url="https://example.com")
    results = await crawl(seed)

    # Get all titles
    titles = [page['title'] for page in results]

    # Get all URLs
    urls = [page['url'] for page in results]

    # Get word counts
    word_counts = {page['url']: page['word_count'] for page in results}

    print(f"Titles: {titles}")
    print(f"URLs: {urls}")
    print(f"Word counts: {word_counts}")

asyncio.run(main())
```

## Filter by Domain

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    seed = Seed(url="https://example.com")
    results = await crawl(seed)

    # Filter external links
    internal_links = []
    for page in results:
        for link in page['links']:
            if link['url'].startswith("https://"):
                internal_links.append(link['url'])

    print(f"Internal links: {len(internal_links)}")

asyncio.run(main())
```

## Headless Mode

```python
import asyncio
from medhira_playwright_crawl import Seed, crawl

async def main():
    # Default: headless=True
    seed = Seed(url="https://example.com", headless=True)
    results = await crawl(seed)

    # Or show browser
    seed = Seed(url="https://example.com", headless=False)
    results = await crawl(seed)

asyncio.run(main())
```
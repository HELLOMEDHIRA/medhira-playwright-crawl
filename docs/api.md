# API Reference

## Seed Class

The Seed class represents the starting point for crawling.

```python
from medhira_playwright_crawl import Seed
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| url | str | Required | Starting URL |
| headless | bool | True | Run browser headless |
| request_timeout | int | 30000 | Request timeout in ms |
| max_tabs | int | 15 | Max concurrent tabs |

### Example

```python
seed = Seed(
    url="https://example.com",
    headless=True,
    request_timeout=30000,
    max_tabs=15
)
```

---

## crawl Function

The main crawling function.

```python
from medhira_playwright_crawl import crawl
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| seed | Seed | Seed configuration |

### Returns

List of dictionaries containing page data.

### Example

```python
results = await crawl(seed)
```

---

## crawl_multiple Function

Crawl multiple seeds concurrently.

```python
from medhira_playwright_crawl import crawl_multiple
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| seeds | List[Seed] | List of seed configurations |

### Returns

List of all crawled pages.

### Example

```python
seeds = [Seed(url="https://example1.com"), Seed(url="https://example2.com")]
results = await crawl_multiple(seeds)
```

---

## Output Format

Each crawled page returns a dictionary with:

| Key | Type | Description |
|-----|------|-------------|
| url | str | Page URL |
| title | str | Page title |
| description | str | Meta description |
| headings | list | H1-H3 headings |
| links | list | Links with text and URL |
| summary | str | (Reserved for AI summary) |
| domain | str | Registered domain |
| tokens | int | Estimated tokens |
| word_count | int | Word count |
| raw_text | str | Extracted text |
| screenshots | list | Base64-encoded screenshots |

---

## Utility Functions

### is_valid_link

Validate a URL string.

```python
from medhira_playwright_crawl import is_valid_link

is_valid_link("https://example.com")  # True or False
```

### count_tokens

Estimate token count.

```python
from medhira_playwright_crawl import count_tokens

count_tokens("Hello world")  # 3
```

### word_counter

Count words in text.

```python
from medhira_playwright_crawl import word_counter

word_counter("Hello world")  # 2
```

### extract_domain

Extract registered domain from URL.

```python
from medhira_playwright_crawl import extract_domain

extract_domain("https://example.com/page")  # "example.com"
```
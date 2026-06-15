# Yellowpages Data — examples

Runnable examples for the **[Yellow Pages Scraper — US Business Leads | from $1.50/1K](https://apify.com/bovi/yellowpages-scraper)** on Apify.

Scrape Yellow Pages US business listings — name, phone, address, website, categories, rating. Bulk lead-gen by search term + location. Dual address parsing, organic/ad flag, clean website URLs. Each record has parse_confidence.

## What you get per record
`business_name` · `categories` · `city` · `is_ad` · `parse_confidence` · `phone` · `rating` · `review_count` · `state` · `street` · `warnings` · `website` · `years_in_business` · `yp_url` · `zip`

## Quickstart
1. Get your Apify token: <https://console.apify.com/account/integrations>
2. Run a language example below. Both call the actor and print the results.

| Example | File |
|---|---|
| Python (`apify-client`) | [`examples/python/run.py`](examples/python/run.py) |
| JavaScript (`apify-client`) | [`examples/javascript/run.js`](examples/javascript/run.js) |
| Sample output (real records) | [`examples/sample_output.json`](examples/sample_output.json) |

## Example input
```json
{
  "searchTerms": "plumbers",
  "location": "Austin, TX",
  "maxResults": 30,
  "includeAds": false,
  "startPage": 1,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ]
  }
}
```

## Links
- **Actor on Apify Store:** <https://apify.com/bovi/yellowpages-scraper>
- **Apify client docs:** [Python](https://docs.apify.com/api/client/python/) · [JavaScript](https://docs.apify.com/api/client/js/)

---
_MIT-licensed examples. The actor runs on the caller's Apify account (you pay platform compute + per-result)._

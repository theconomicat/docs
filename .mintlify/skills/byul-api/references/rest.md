# REST reference

Base address `https://data.byul.ai/v1`. Every request is `GET`, except `POST /v1/answers`, with `Authorization: Bearer $BYUL_API_KEY` (or `X-API-Key`). Exact schemas: https://data.byul.ai/openapi.json.

## Response headers

| Header | Meaning |
| --- | --- |
| `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` | Per-minute limit. Reset is Unix time in seconds |
| `X-Quota-Limit`, `X-Quota-Remaining`, `X-Quota-Reset` | Monthly quota. Reset is Unix time in seconds |
| `Retry-After` | Seconds to wait, on `429` and `503`. The error body has the same value as `retry_after_seconds`, or `reset_at` on `quota_exceeded` |
| `X-Request-Id` | Include it when you report a problem |

`400` and `404` responses count toward the monthly quota. `401`, `429` and `5xx` do not, and no response of `POST /v1/answers` does. Limits belong to the account and are shared by every key and by REST, MCP and WebSocket connection attempts.

## Reading older articles

```python
params = {"since": "2026-12-26T00:00:00Z", "min_importance": 7}
while True:
    page = requests.get(URL, headers=HEADERS, params=params, timeout=10).json()
    for article in page["data"]:
        handle(article)
    if not page["has_more"]:
        break
    params["before"] = page["next_cursor"]  # keep the same filters
```

## Market datasets

`GET /v1/data` lists them without using quota. `GET /v1/data/{dataset}` returns `{ data, dataset, as_of, collected_at, has_more }` and has no cursor.

| `dataset` | Contents | `symbols` filter |
| --- | --- | --- |
| `institutional-trades` | Changes in 13F portfolios | Yes |
| `insider-trades` | Form 4 insider trades | Yes |
| `fails-to-deliver` | Fails-to-deliver | Yes |
| `treasury-auctions` | US Treasury auctions | No |
| `money-market-funds` | Money market fund assets | No |
| `crypto-fear-greed` | Crypto Fear & Greed Index | No |

Each dataset describes a past date. Show `as_of` and `dataset.source.attribution` next to every value. Parameters and row fields of each dataset: https://docs.byul.ai/market-data.md.

## Terms that affect code

- Show `source.name` unchanged and link to `url` wherever a headline is shown.
- Do not rewrite headlines.
- Delete withdrawn articles within 24 hours: `GET /v1/removals` once a day.
- Full terms: https://docs.byul.ai/sources-and-terms.md.

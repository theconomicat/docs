---
name: byul-api
description: Integrate the byul.ai market news API (REST, WebSocket and MCP) into an app or agent. Use when the user mentions byul.ai, BYUL_API_KEY, data.byul.ai or docs.byul.ai, or asks to fetch, poll, stream, store or alert on byul.ai financial news headlines, importance scores, ticker news or its market datasets (13F changes, insider trades, fails-to-deliver, Treasury auctions, money market fund assets, Crypto Fear & Greed), or to get written answers with sources from byul.ai (POST /v1/answers).
compatibility: Needs network access to data.byul.ai and a byul.ai API key in the BYUL_API_KEY environment variable.
metadata:
  author: byul.ai
  version: "1.1.0"
  docs: https://docs.byul.ai
---

# byul.ai API

byul.ai returns financial news headlines with importance scores, tickers, the source and a link, plus six market datasets. It is newer than most training data. Use only what this file, the pages it links to or https://data.byul.ai/openapi.json document. Do not guess endpoints, parameters or fields.

## Workflow

1. Pick the interface from the table below. Default to REST polling. For written answers to questions, use "Answers" instead of the polling loop.
2. Start from the polling loop in this file, or from the page for the interface.
3. Call `GET /v1/usage` and read `data.plan`. Pick the interval from "Polling interval by plan".
4. Check your code against "Mistakes to avoid".
5. Run the commands in "Verify" and show the user the HTTP status and the first headline with its source.

The key is in `BYUL_API_KEY`. If it is not set, ask the user to create one at https://www.byul.ai/developers/dashboard.

## Interfaces

| Goal | Interface | Address | Plans |
| --- | --- | --- | --- |
| Use news or datasets in code | REST | `https://data.byul.ai/v1` | All |
| Receive articles as they arrive | WebSocket | `wss://data.byul.ai/v1/stream` | Pro, Business |
| Let an AI assistant query news itself | MCP | `https://data.byul.ai/mcp` | All |

All three take `Authorization: Bearer $BYUL_API_KEY`. There is no OAuth, no SDK and no sandbox. `GET https://data.byul.ai/` returns these addresses as JSON without a key.

## REST

| Request | Response | Monthly quota |
| --- | --- | --- |
| `GET /v1/news` | `{ data: [article], next_cursor, latest_cursor, has_more }` | 1 |
| `GET /v1/news/{id}` | `{ data: article }` | 1 |
| `GET /v1/data` | `{ data: [dataset] }` | 0 |
| `GET /v1/data/{dataset}` | `{ data: [row], dataset, as_of, collected_at, has_more }` | 1 |
| `GET /v1/usage` | `{ data: { plan, minute, month, ai_credits } }` | 0 |
| `GET /v1/sources` | `{ data: [{ id, name, domain, fields }] }` | 0 |
| `GET /v1/removals` | `{ data: [{ id, removed_at }] }` | 0 |
| `POST /v1/answers` | `{ data: answer, credits }` or an event stream | 0. Costs credits |

Query parameters of `GET /v1/news`. Any other parameter returns `400`.

| Parameter | Value |
| --- | --- |
| `symbols` | Up to 20 tickers, comma-separated: `NVDA,005930.KS` |
| `category` | `global`, `crypto` or `korea` |
| `min_importance` | 0 to 10 |
| `source` | Up to 20 ids from `GET /v1/sources`, comma-separated |
| `breaking` | `true` or `false` |
| `since`, `until` | RFC 3339 with a time zone: `2026-12-26T00:00:00Z`. Compared with `created_at` |
| `limit` | 1 to 50, default 20. Lowered to the plan maximum |
| `before` | `next_cursor` of the previous response. Older articles |
| `after` | `latest_cursor` of the previous response. Newer articles, oldest first |

Article fields: `id`, `title`, `title_ko`, `title_ja`, `key_points` (`{ en, ko, ja }` arrays), `importance` (0 to 10), `sentiment` (`positive`, `negative`, `neutral`), `symbols`, `category`, `breaking`, `source` (`{ id, name, domain }`), `url`, `published_at`, `created_at`. These can be `null`: `title_ko`, `title_ja`, `key_points`, `importance`, `sentiment`, `category`, `published_at`.

Errors are JSON with a stable `code`. Branch on `code`.

| Status | `code` | Retry | Action |
| --- | --- | --- | --- |
| 400 | `invalid_parameter`, `invalid_cursor`, `key_in_query` | No | Fix the request. On `invalid_cursor` start again without a cursor |
| 401 | `invalid_key` | No | Stop and report |
| 402 | `insufficient_credits` | No | Only on `POST /v1/answers`. Stop and report |
| 403 | `https_required`, `plan_required` | No | Use `https://`. The plan does not include this request |
| 404 | `not_found` | No | |
| 429 | `rate_limited` | Yes | Wait `retry_after_seconds` seconds (body field, same value as the `Retry-After` header) |
| 429 | `quota_exceeded` | No | Stop until `reset_at` (body field, RFC 3339) |
| 500, 503 | `internal_error`, `temporarily_unavailable` | Yes | Wait `retry_after_seconds` seconds if present |

## Answers

`POST /v1/answers` returns a written answer to a market question with numbered sources. It is paid with credits (`fast` 15, `research` 50), not with the monthly quota.

```bash
curl "https://data.byul.ai/v1/answers" --max-time 130 \
  -H "Authorization: Bearer $BYUL_API_KEY" -H "Content-Type: application/json" \
  -d '{"question": "What is the latest on NVDA?", "mode": "fast"}'
```

- Body: `question` (3 to 2,000 characters), `mode` (`fast` by default, or `research`, which also reads the web), `stream` (`false` by default). Any other field returns `400`.
- Response: `{ data: { id, mode, question, answer, sources: [{ index, type, title, url, publisher, published_at }], created_at }, credits: { charged, remaining } }`. `[1]` in `answer` points to `sources[].index`. `type` is `news`, `data` or `web`. `publisher` and `published_at` can be `null`.
- With `"stream": true` the response is `text/event-stream`: `answer.started` `{ id, mode, created_at }`, then `answer.delta` `{ text }` many times, then `answer.completed` with the same object as the JSON response. A failure after the start is the event `error` `{ code, detail, request_id }`. Lines that start with `:` are comments.
- `402` `insufficient_credits`: stop. `429` `rate_limited` (answers per minute or in progress) and `503`: wait `retry_after_seconds`, then send again.
- Use a timeout of 120 seconds or more and never send again after a timeout: an abandoned request is still charged. A refused request is not charged, and credits for an answer byul.ai could not deliver come back by themselves.
- Credits per plan: Free 15 once, Dev 75 a month, Pro 1,000, Business 6,000. Answers per minute: 1, 2, 10, 30. In progress at a time: 1, 1, 3, 10.
- `answer` is text that can contain short Markdown lists. Answers have no prices, charts or investment advice, and such questions are still charged. Show `sources` with links wherever the answer is shown.
- `ai_credits.remaining` in `GET /v1/usage` is the balance.
- Details and streaming code: https://docs.byul.ai/ai-agents.md

## Polling loop

```python
# pip install requests
import json, os, time
from pathlib import Path
import requests

URL = "https://data.byul.ai/v1/news"
HEADERS = {"Authorization": f"Bearer {os.environ['BYUL_API_KEY']}"}
FILTERS = {"min_importance": 7}   # sent on every request, also with a cursor
INTERVAL = 300                    # seconds. 300 fits Dev. 60 or less needs Pro
STATE = Path("byul_state.json")
state = json.loads(STATE.read_text()) if STATE.exists() else {"cursor": None, "seen": []}

def handle(article):
    title = article["title_ko"] or article["title"]
    print(f'{title} ({article["source"]["name"]}) {article["url"]}')

while True:
    params = dict(FILTERS)
    if state["cursor"]:
        params["after"] = state["cursor"]
    try:
        res = requests.get(URL, headers=HEADERS, params=params, timeout=10)
    except requests.RequestException:
        time.sleep(INTERVAL)
        continue
    if not res.ok:
        problem = res.json() if "json" in res.headers.get("Content-Type", "") else {}
        code = problem.get("code")
        if code == "invalid_cursor":
            state["cursor"] = None
            continue
        if code == "rate_limited" or res.status_code >= 500:
            time.sleep(problem.get("retry_after_seconds", INTERVAL))
            continue
        raise SystemExit(f"{res.status_code} {code}: {problem.get('detail')}")
    page = res.json()
    articles = page["data"] if state["cursor"] else page["data"][::-1]
    for article in articles:
        if article["id"] not in state["seen"]:
            handle(article)
            state["seen"] = (state["seen"] + [article["id"]])[-1000:]
    more_waiting = state["cursor"] is not None and page["has_more"]
    state["cursor"] = page["latest_cursor"]
    STATE.write_text(json.dumps(state))
    if not more_waiting:
        time.sleep(INTERVAL)
```

## Mistakes to avoid

- Unknown query parameters return `400`. `q`, `query`, `symbol`, `ticker`, `page`, `offset`, `from`, `to`, `sort` and `lang` do not exist.
- `next_cursor` goes only into `before`, `latest_cursor` only into `after`. Never both.
- A cursor does not remember filters. Send the same filters on every request.
- Loop on `has_more`, not on the number of articles. A page can be short or empty.
- Save `latest_cursor` after every response. It is present when `data` is empty.
- Without a cursor and with `before` the order is newest first. With `after` it is oldest first.
- `title_ko`, `title_ja` and `key_points` are `null` for most sources. Fall back to `title`.
- All times are UTC. `since` and `until` need a time zone. A bare date returns `400`.
- Korean tickers look like `005930.KS`.
- There is no keyword search, article body, summary, author, image, price, quote or candle.
- `POST /v1/answers` takes a JSON body with only `question`, `mode` and `stream`. There is no `model`, `messages` or conversation history.
- Two kinds of `429`: wait on `rate_limited`, stop on `quota_exceeded`.
- Never retry `401`. 300 of them in one minute block the IP address for 10 minutes.
- No CORS headers. Call from a server, a script or a desktop app, not from a web page.
- A key in the URL returns `400` `key_in_query`.
- REST `limit` is 1 to 50, and above 50 returns `400`. A value above the plan maximum (Free 5, Dev 20, Pro and Business 50) is lowered and the response does not say so. The MCP tools accept 1 to 1,000, lower it and report `applied_limit`.
- Articles older than the plan's history are left out without an error: Free 24 hours, Dev 7 days, Pro 365 days, Business all. Free also hides the last 60 minutes.
- With `after`, a recent article comes again when its `importance` is set or rises. Store by `id` and overwrite.
- Wherever a headline is shown, show `source.name` unchanged and link to `url`. Do not rewrite the headline.
- Delete withdrawn articles within 24 hours: call `GET /v1/removals` once a day.

## Polling interval by plan

| Plan (`data.plan`) | Requests a month | Requests a minute | Articles per request | Shortest steady interval |
| --- | --- | --- | --- | --- |
| `free` | 50 | 5 | 5 | None. For checking the connection and the format |
| `dev` | 10,000 | 30 | 20 | 5 minutes |
| `pro` | 1,000,000 | 300 | 50 | 5 seconds, or WebSocket |
| `business` | 5,000,000 | 600 | 50 | 5 seconds, or WebSocket |

## Verify

```bash
# 200 expected. Uses no quota
curl -s -w "\n%{http_code}\n" "https://data.byul.ai/v1/usage" -H "Authorization: Bearer $BYUL_API_KEY"
# 200 expected. Uses one request
curl -s -w "\n%{http_code}\n" "https://data.byul.ai/v1/news?limit=1" -H "Authorization: Bearer $BYUL_API_KEY"
```

On Free, `200` with an empty `data` is normal.

## More

| Topic | In this skill | In the docs |
| --- | --- | --- |
| Every endpoint, dataset and header | `references/rest.md` | https://docs.byul.ai/ai-agents.md |
| WebSocket messages and resuming | `references/websocket.md` | https://docs.byul.ai/websocket.md |
| MCP setup and tools | `references/mcp.md` | https://docs.byul.ai/mcp-server.md |
| The full list of mistakes | `references/common-mistakes.md` | https://docs.byul.ai/ai-agents.md |
| Every page | | https://docs.byul.ai/llms.txt |

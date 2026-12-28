# WebSocket reference

Address `wss://data.byul.ai/v1/stream`. Plans: Pro (3 connections) and Business (10). On Free and Dev the handshake returns `403` `plan_required`. Full page: https://docs.byul.ai/websocket.md.

## Connect

- Send `Authorization: Bearer $BYUL_API_KEY` on the handshake.
- A client that cannot set headers sends `{ "type": "auth", "key": "..." }` as the first message within 5 seconds.
- The URL takes no parameters. A key in the URL returns `400` `key_in_query`.
- The server answers `{ "type": "ready", "plan", "limits", "heartbeat_seconds" }`.
- Messages do not count toward the monthly quota. Each connection attempt counts once in the per-minute limit.

## Subscribe

Nothing arrives before a subscription.

```json
{
  "type": "subscribe",
  "id": "chips",
  "channel": "news",
  "filter": { "symbols": ["NVDA", "AMD"], "min_importance": 7 },
  "after": "CURSOR_FROM_THE_LAST_MESSAGE"
}
```

- `id` is required: 1 to 64 letters, digits, `_`, `.`, `:` or `-`.
- `filter` keys: `symbols` (array, up to 100), `category`, `min_importance`, `source` (array), `breaking`. There is no `since` or `until`.
- `after` is optional and resumes from a cursor.
- Up to 10 subscriptions per connection.

## Messages

| `type` | Action |
| --- | --- |
| `subscribed` | Save `cursor` |
| `news.created` | Store `data` by `data.id`. Save `cursor` |
| `news.updated` | Overwrite the stored article |
| `news.removed` | Delete every id in `data` within 24 hours |
| `resume_gap` | Some missed articles were not sent. Call `GET /v1/news` with the same filter and `after` set to the `cursor` of this message until `has_more` is `false` |
| `reconnect` | Connect again after `delay_ms` milliseconds |
| `error` | Read `code` |

Ignore message types you do not know.

## Resume

Keep the last `cursor` of each subscription. After a disconnect, subscribe with the same filter and that cursor as `after`. Resuming covers up to 500 articles and 24 hours. An article can arrive twice, so store by `data.id` and overwrite.

Resumes are counted per account: 30 on Pro and 100 on Business, refilled over 5 minutes. Past that the subscription starts from now with `resume_gap` (`reason: "unavailable"`) and no `news.removed` for the time away: read the gap with `GET /v1/news` and withdrawn ids with `GET /v1/removals`. Reconnect with a growing wait, not in a tight loop.

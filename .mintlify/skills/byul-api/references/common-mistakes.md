# Common mistakes

The maintained list is the "Mistakes to avoid" table at https://docs.byul.ai/ai-agents.md. This file adds the cases that `SKILL.md` leaves out.

| Topic | What the API does | Write this |
| --- | --- | --- |
| Time filter | `since` and `until` compare with `created_at`, the time byul.ai received the article, not `published_at` | Sort and filter by `created_at` |
| Time zone in a URL | `+` in `+09:00` must be encoded | `%2B09:00`, or use `Z` |
| Tickers | Case does not matter. With a `symbols` filter, articles without symbols are left out | Use the form `symbols` has in responses |
| Translated fields | `GET /v1/sources` lists in `fields` which sources provide `title_ko`, `title_ja` and `key_points` | Do not wait for a translation |
| `next_cursor` | Always `null` on a request with `after` | Use `has_more` and `latest_cursor` there |
| Empty poll | Counts as one request | Size the interval from the plan |
| `has_more` with `after` | More articles are waiting | Call again at once with the new `latest_cursor` |
| `http://` | `403` `https_required`. No redirect | Always `https://` |
| `limit` over 50 | `400` in REST. The MCP tools accept up to 1,000 and lower it to the plan maximum | Stay at 50 or below in REST |
| WebSocket filter | `symbols` and `source` are arrays. No `since` or `until` | See `websocket.md` |
| WebSocket on Free or Dev | Handshake returns `403` `plan_required` | Poll over REST |
| Market data | No cursor. `as_of` is a past date | Show `as_of` and the attribution |
| MCP from a browser | A request with another site's `Origin` returns `403` | Connect from a server or a desktop client |

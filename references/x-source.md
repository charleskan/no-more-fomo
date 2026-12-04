# X Data Source Adapter

## 1. Provider Selection (Dual-Path)

1. **Primary — Grok Bot built-in public X MCP.** Use it whenever the runtime exposes
   `get_users_by_usernames`, `get_users_posts`, and `search_posts_all`. It needs no login
   or `accounts.db`.
2. **Fallback — Local `twscrape`.** Use it only if the runtime lacks the native MCP
   (for example, local Claude Code outside Grok Bot), the MCP is unavailable, or its
   daily quota is exhausted. Both local `twscrape` and `$HOME/accounts.db` must exist.
3. **Graceful degradation.** If neither provider is available or both fail, skip the X
   section for the day, continue the rest of the digest, and note the gap in the digest
   footer and beginner briefing.

## 2. Logical Operations & Normalized Record Contract

[Phase 1](process.md) and [Phase 2](phase2.md) use these operations. All cover the
last 24 hours in UTC.

| Operation | Inputs |
|-----------|--------|
| `fetch_kol_posts` | Tier 1 KOLs, Tier 2 with `--full`, CLI `@handle` arguments, and `config.yaml` overrides in `twitter.add` and `twitter.remove`. |
| `search_tag_posts` | `config.yaml` entries in `twitter.tags`, e.g. `#LLM` with `min_faves: 50`. |
| `search_domain_posts` | `config.yaml` entries in `twitter.domains`, e.g. `arxiv.org` with `min_faves: 100`. |
| `search_topic_posts` | Up to five Phase 2 hot topics. |

| Field | Normalized value |
|-------|------------------|
| `id` | Post ID. |
| `url` | Canonical `https://x.com/{username}/status/{id}`. |
| `created_at` | ISO-8601 UTC timestamp. |
| `author_username` | Author's handle without `@`. |
| `full_text` | Complete post text, including content beyond 280 characters. |
| `expanded_urls` | Real external URLs such as arXiv, GitHub, HuggingFace, or blogs. Omit bare `t.co` links and media self-links such as `pic.x.com`, `*/photo/*`, and `*/video/*`. |
| `like_count` | Integer like count. |
| `retweet_count` | Integer retweet count. |
| `quoted_post` | Optional quoted post context containing body, metrics, and URL. |

## 3. Primary Provider: Grok Bot Native X MCP (Live-Verified Spec)

### Tool Names (NO prefix)

Call `get_users_by_usernames` (plural), `get_users_posts`, and `search_posts_all`
directly. Omit `x.` and `mcp__` prefixes and ignore schema prose that mentions
`get_users_by_username` (singular).

### Handle Resolution (`get_users_by_usernames`)

- Pass all target handles in one call as a JSON array of strings in `usernames`
  (`minItems: 1`, `maxItems: 100`). Ignore schema prose describing a comma-separated
  string. Tier 1 has 16 handles and `--full` has 22 before overrides.
- Also pass `"user.fields": ["username", "id", "name"]`.
- Lookup is case-insensitive. Read canonical casing from `data[]`. Missing handles
  appear in `errors[]` without failing the batch. Skip them and note them in caveats.
- Map legacy `cursor_ai` to `Cursor` before resolving. `@cursor_ai` returns 404 and
  the canonical account ID is `19525217`.
- Resolve handles each run. One batch call is negligible against the 1,000-call daily
  quota and tracks renames automatically. Do not persist a local handle-to-ID cache.

### KOL Timelines (`fetch_kol_posts` → `get_users_posts`)

Compute `START_TIME` as 24 hours ago in ISO-8601 UTC `Z` format, for example
`2026-12-03T07:00:00Z`. Never pass `since_id` alongside `start_time`. Call
`get_users_posts` in parallel for each resolved numeric string ID, subject to pacing.

```json
{
  "id": "<numeric_user_id_string>",
  "start_time": "<YYYY-MM-DDTHH:MM:SSZ>",
  "exclude": ["replies", "retweets"],
  "max_results": 25,
  "post.fields": ["text", "created_at", "public_metrics", "entities", "note_post", "conversation_id", "author_id"],
  "expansions": ["author_id", "username", "referenced_posts"],
  "user.fields": ["username", "id", "name"]
}
```

- **Hard cap of 25 posts per call.** Always pass `"max_results": 25`. The MCP silently
  lowers 50 to 25.
- **Only `@_akhaliq` can use a second page.** If page 1 has `meta.next_token` and
  `data[24].created_at >= start_time`, repeat the request once with
  `"pagination_token": "<meta.next_token>"` and `"max_results": 25`. The request
  parameter is `pagination_token`. Cap the timeline at two pages of 25 posts.
  Fetch one page of up to 25 posts for every other KOL.
- **Quote tweets and reply leakage.** The exclusions retain originals and commentary
  quotes (`referenced_tweets[].type == "quoted"`). Self-replies in threads and other
  replies can leak through. Drop any post with `type == "replied_to"` in
  `referenced_tweets[]` client-side unless explicitly reading a thread.

### Tags, Domains & Phase 2 Topic Search (`search_posts_all`)

Always pass the same `post.fields`, `expansions`, and `user.fields` as for timelines.
They supply `entities.urls`, `includes.users`, and full
`https://x.com/{username}/status/{id}` links and avoid `/i/status/{id}` links.

```json
{
  "query": "<query>",
  "start_time": "<YYYY-MM-DDTHH:MM:SSZ>",
  "sort_order": "relevancy",
  "max_results": 25,
  "post.fields": ["text", "created_at", "public_metrics", "entities", "note_post", "conversation_id", "author_id"],
  "expansions": ["author_id", "username", "referenced_posts"],
  "user.fields": ["username", "id", "name"]
}
```

| Operation | Query | Client-side filter |
|-----------|-------|--------------------|
| `search_tag_posts` | `<tag> -is:reply -is:retweet`, e.g. `#LLM -is:reply -is:retweet` | `public_metrics.like_count >= min_faves` |
| `search_domain_posts` | `url:<domain> -is:reply -is:retweet`, e.g. `url:arxiv.org -is:reply -is:retweet` | `public_metrics.like_count >= min_faves` |
| `search_topic_posts` | `<TOPIC_NAME> -is:reply -is:retweet`, up to five topics | `public_metrics.like_count > 200`. Exclude KOLs already in the digest. Skip the topic if more than 80% overlaps with the digest. |

For optional thread lookup, use `conversation_id:<id>`.

- The MCP silently strips `min_faves:N` from queries, so results can include posts
  with zero likes. Always use `"sort_order": "relevancy"` and filter
  `public_metrics.like_count` client-side.
- The MCP also strips `-filter:replies` and `-filter:retweets`. Always use
  `-is:reply -is:retweet` for these searches.
- Use `start_time` for the rolling window. The MCP rewrites `since:YYYY-MM-DD` to
  midnight (`00:00:00Z`). Never pass `since_id` alongside `start_time`.

### Live JSON Field Mapping (Request vs Response Naming Trap)

Requests use `note_post` and `referenced_posts`. Live responses use `note_tweet`,
`referenced_tweets`, and `includes.tweets`.

| Field | Live response mapping |
|-------|-----------------------|
| `id` | `data[].id` |
| `url` | `data[].url` carries the canonical URL for top-level posts. Entries in `includes.tweets[]` have no `url`. For a quote, use the matching `entities.urls[].expanded_url` on the quoting post or build the status URL from the referenced ID and the quoted author's handle when available. |
| `created_at` | `data[].created_at` |
| `author_username` | Join `data[].author_id` to `includes.users[].id` and use the matched `username`. Do not read `data[].username`. |
| `full_text` | Use `data[].note_tweet.text` when present and `data[].text` otherwise. Checking only `note_post` misses the full text. |
| `expanded_urls` | Both text fields can still contain `t.co` links. Read `data[].entities.urls[]` and `data[].note_tweet.entities.urls[]`. Prefer `unwound_url ?? expanded_url` and omit bare `t.co` and media self-links (`pic.x.com`, `*/photo/*`, `*/video/*`). The requested entities supply the real URLs without a `curl -sI` expansion step. |
| `like_count` / `retweet_count` | `data[].public_metrics.like_count` / `data[].public_metrics.retweet_count` |
| `quoted_post` | For a `referenced_tweets[]` entry with `type == "quoted"`, match its ID in `includes.tweets[]` and read `note_tweet.text ?? text` and `public_metrics`. The quoted author is often absent from `includes.users[]`. The quoting post's `entities.urls[].expanded_url` usually supplies the quoted status link. |

### Rate-Limit Budget & Pacing

- **30 calls/minute**, resetting at `:00` each minute, and **1,000 calls/day**,
  resetting at `00:00 UTC`. Each call returns at most **25 posts**.
- A default run uses about 17–22 calls in Phase 1 and up to five in Phase 2, for
  about 22–27 total with all five topic calls (<3% of the daily quota).
- If Phase 1 exceeds 25 X calls (e.g. `--full` with 22 KOLs plus tags, domains, and
  custom handles), send batches of at most 25 calls per minute. Wait for the next
  `:00` UTC minute window before sending the remaining batch.

## 4. Fallback Provider: Local `twscrape` (Non-Grok-Bot Environments)

Install with `pipx install twscrape` and `pipx inject twscrape curl-cffi`. The binary
is at `~/.local/bin/twscrape`. Use burner account cookie auth with `auth_token` and
`ct0` from the browser session.

```bash
DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" add_cookie "handle" "auth_token=...; ct0=..."
DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" accounts
```

Verify the account shows `active=1`. Always prefix `DO_NOT_TRACK=1` and pass the
absolute `--db "$HOME/accounts.db"` path. With no `--db`, the path resolves relative
to the current working directory and can silently return zero tweets.

Set `SINCE` to the UTC date 24 hours ago (`YYYY-MM-DD`). Because `since:` takes
a date, filter returned timestamps to the exact rolling 24-hour window.

```bash
# KOLs
DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" search "(from:a OR from:b OR from:c) since:$SINCE -filter:replies" --limit 20

# Tags
DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" search "#LLM since:$SINCE min_faves:50" --limit 30

# Domains
DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" search "url:arxiv.org since:$SINCE min_faves:100" --limit 30

# Phase 2 topics
DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" search "TOPIC_NAME min_faves:50 since:$SINCE" --limit 15
```

Combine KOL handles to stay within the shared burner budget of roughly 10 searches
per run. Use the configured thresholds for tags and domains.

Read one JSON record per line. Map `id` and `url` directly (the URL is already a
full `x.com` link), convert `date` to ISO-8601 UTC, and map `user.username` to
`author_username`. Use `rawContent` for `full_text` and extract external links
from it (URLs are already expanded). Map `likeCount` and `retweetCount` to
`like_count` and `retweet_count`.

If the burner account is locked, run
`DO_NOT_TRACK=1 twscrape --db "$HOME/accounts.db" relogin_failed` or skip X for the day.

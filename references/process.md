# Process — Phase 1

## Prerequisites

- **Twitter/X (Primary)** — Grok Bot's built-in public X MCP
  (`get_users_by_usernames`, `get_users_posts`, `search_posts_all`) requires zero local
  setup, no login, and no `accounts.db`. See [references/x-source.md](x-source.md).
- **twscrape (Fallback, optional)** — for runs without available native X MCP
  (e.g., local Claude Code). See [references/x-source.md](x-source.md) for setup and
  cookie authentication.
- **curl** — RSS feeds and HN API (standard on all systems)
- **Jina Reader** — free, no auth needed (`https://r.jina.ai/URL`)
- **baoyu-youtube-transcript** (optional) — podcast transcript download. Path: `~/.claude/plugins/ljg-skills/.agents/skills/baoyu-youtube-transcript`. Falls back to yt-dlp.
- **bun** (optional) — runtime for youtube-transcript scripts
- **yt-dlp** — podcast YouTube subtitles (fallback)

## Step 1: Fetch All Sources (PARALLEL)

Launch ALL fetches in parallel. **First read `~/.no-more-fomo/config.yaml` if it exists, then merge with defaults.**

**Twitter/X.** Run X fetches alongside all non-X source fetches over a rolling 24h
UTC window using [references/x-source.md](x-source.md). Use `fetch_kol_posts` for
Tier 1, Tier 2 with `--full`, CLI `@handle` arguments, and `config.yaml` overrides
(`twitter.add` and `twitter.remove`). Use `search_tag_posts` for `twitter.tags` and
`search_domain_posts` for `twitter.domains`.

- Resolve all handles in one `get_users_by_usernames` call with a JSON array of
  strings. Fetch timelines with `get_users_posts` in parallel using `max_results: 25`.
  Only fetch a second page for `@_akhaliq` when there is a next-page token and the
  25th post falls within the 24h window. Cap the timeline at 50.
- Run tag and domain searches with `search_posts_all` using `-is:reply -is:retweet`,
  `sort_order: "relevancy"`, and `start_time`. Apply the configured thresholds to
  `public_metrics.like_count` client-side.
- If Phase 1 exceeds 25 X calls, pace them in batches of at most 25 per minute.
  If native MCP is unavailable or its daily quota is exhausted, follow the local
  `twscrape` fallback in [references/x-source.md](x-source.md).

**AI Lab Blogs:**
```bash
curl -s "https://r.jina.ai/https://deepmind.google/blog/rss.xml"
curl -s "https://r.jina.ai/https://www.anthropic.com/news"
curl -s "https://r.jina.ai/https://openai.com/blog/rss.xml"
```

**Podcasts:**
```bash
curl -s "https://r.jina.ai/https://rss.art19.com/no-priors-ai"
curl -s "https://r.jina.ai/https://api.substack.com/feed/podcast/1084089.rss"
curl -s "https://r.jina.ai/https://apple.dwarkesh-podcast.workers.dev/feed.rss"
curl -s "https://r.jina.ai/https://feeds.megaphone.fm/trainingdata"
```

**arxiv Papers:**
```bash
curl -s "https://export.arxiv.org/api/query?search_query=(cat:cs.AI+OR+cat:cs.CL)+AND+abs:%22AI+agent%22&sortBy=submittedDate&sortOrder=descending&max_results=10"
```

**HuggingFace Daily Papers:**
```bash
curl -s "https://huggingface.co/api/daily_papers?limit=20"
```

**HackerNews:**

Check `config.yaml` for `hn.mode`. Default is `ai-only`.

```bash
# ai-only mode (default):
YESTERDAY=$(python3 -c "import time; print(int(time.time()) - 86400)")
curl -s "https://hn.algolia.com/api/v1/search?query=ai+agent&tags=story&numericFilters=created_at_i%3E$YESTERDAY&hitsPerPage=20"
curl -s "https://hn.algolia.com/api/v1/search?query=LLM+OR+GPT+OR+Claude+OR+Gemini&tags=story&numericFilters=created_at_i%3E$YESTERDAY&hitsPerPage=15"

# frontpage mode:
curl -s "https://hacker-news.firebaseio.com/v0/topstories.json" | python3 -c "import json,sys; ids=json.load(sys.stdin)[:30]; print('\n'.join(str(i) for i in ids))" | xargs -I{} curl -s "https://hacker-news.firebaseio.com/v0/item/{}.json"
```

Always append `extra_queries` from config (e.g. "Linux"):
```bash
curl -s "https://hn.algolia.com/api/v1/search?query=Linux&tags=story&numericFilters=created_at_i%3E$YESTERDAY&hitsPerPage=10"
```

**General Tech (if `general_tech.enabled: true` in config):**
```bash
curl -s "https://r.jina.ai/https://www.v2ex.com/"
curl -s "https://r.jina.ai/https://www.v2ex.com/?tab=tech"
curl -s "https://r.jina.ai/https://www.linuxtoday.com/"
curl -s "https://r.jina.ai/https://lwn.net/headlines/newrss"
```

## Step 2: Parse & Extract

- Normalize X records using [references/x-source.md](x-source.md). Use canonical
  `url` (`https://x.com/{username}/status/{id}`), `created_at`, and `full_text`
  (`note_tweet.text` when present, otherwise `text`). Take `like_count` and
  `retweet_count` from `public_metrics`. Join `author_id` to `includes.users[].id`
  to get `author_username`.
- Build `expanded_urls` from `entities.urls[]` and `note_tweet.entities.urls[]`,
  preferring `unwound_url ?? expanded_url`. Omit bare `t.co` links and media
  self-links (`pic.x.com`, `*/photo/*`, and `*/video/*`). Requested entities supply
  expanded links without a `curl -sI` step.
- Drop posts with `referenced_tweets[].type == "replied_to"`, since
  `exclude: ["replies"]` can still let replies through. For entries with
  `type == "quoted"`, match the ID in `includes.tweets[]` for quoted context and
  use the matching `entities.urls[].expanded_url` on the quoting post for the
  quoted URL. Follow the adapter's URL mapping if that link is absent.
- When using local `twscrape`, map its JSONL records as specified in
  [references/x-source.md](x-source.md).

**Every digest item MUST have at least one clickable link.**

## Step 3: Filter

| Source | Window | Quality threshold |
|--------|--------|-------------------|
| Twitter | 24h | `like_count > 100` (@_akhaliq), `> 50` (others) |
| Blogs | 7 days | Skip non-technical (hiring, events) |
| Podcasts | 7 days | Title + date + description + link |
| HN | 24h | `points > 20` |

- Include original tweets and quote tweets with commentary
- Exclude pure retweets and reply threads
- **Dedup vs previous day:** If previous digest exists, skip repeated items

## Step 4: Enrich

After filtering, enrich all unique URLs in parallel:

**arxiv papers:** `curl -s "https://r.jina.ai/https://arxiv.org/abs/PAPER_ID" | head -80`
Extract: title, authors (first 3), abstract (first 2 sentences).

**GitHub repos:** `curl -s "https://api.github.com/repos/OWNER/REPO" | python3 -c "..."`

**HuggingFace models:** `curl -s "https://r.jina.ai/https://huggingface.co/MODEL_ID" | head -40`

**What "enriched" looks like:**

| Before (bad) | After (good) |
|-------------|-------------|
| `**FASTER** — paper \| @_akhaliq` | `**FASTER** — 将 VLA 推理速度提升 5x... \| [arxiv](...) [github](...) \| @_akhaliq \| 33L` |

## Step 5: Categorize

| Section (zh) | Section (en) | Content |
|--------------|-------------|---------|
| 模型与发布 | Models & Releases | New models, checkpoints, API launches |
| 工具与演示 | Tools & Demos | Libraries, frameworks, open-source tools |
| AI Agents | AI Agents | Agent frameworks, benchmarks |
| 实验室动态 | Lab Updates | DeepMind / Anthropic / OpenAI blog highlights |
| 播客 | Podcasts | New episodes (last 7 days) |
| HN 讨论 | HN Threads | Top HN discussions |
| 行业动态 | Industry | Company announcements, funding, policy |
| HF 热门论文 | HF Trending Papers | HuggingFace community-upvoted papers |
| arxiv: [主题] | arxiv: [Topic] | Per-topic arxiv search results |
| 通用技术 | General Tech | V2EX hot, Linux news, non-AI HN (if enabled) |
| 发现 | Discovery | Phase 2: s.jina.ai web search results |

## Step 6: Format & Output

Save to `~/no-more-fomo/YYYY-MM-DD.md`. See `references/template.md` for full output format.

Primary digest is always in English. After saving, automatically translate to Chinese as `YYYY-MM-DD-zh.md` (skip with `--en-only`).

## Step 7: Relevance Check

If user has CLAUDE.md or memory files with project keywords, tag matching items with `[RELEVANT]`.

## Step 8: Beginner Briefing to User (default ON, skip with `--no-brief`)

The final chat message is a **spoken-style briefing for someone new to AI news**,
not a file list or a stats dump. Assume the reader does not know the jargon and
does not want to click links — they want to be *told* what happened and why.

Write it in the user's language (Chinese briefing for a zh digest). Structure:

1. **One-line takeaway** — "if you only remember one thing today, it's X."
2. **The 3–5 items that actually matter — each run through the SAME three questions**
   (translate the headings into the user's language):
   - **What's this about?** — the news in 1–2 plain sentences.
   - **What exactly is XXX?** — take the one term/name a newcomer
     would trip on and define it from scratch, everyday analogy if useful.
   - **What's the community saying?** — lead with a one-line signal
     (HN points & comment counts, or tweet engagement), then **list the discussion
     topics as a numbered list (1, 2, 3…)**, each a distinct angle the community
     raised. No discussion signal → say so and give the significance instead.
3. **The long tail in one sentence** — "also today: two new coding models, a
   right-to-repair ruling, and four agent-training papers" — do not enumerate.
4. **Gaps & caveats in plain terms** — what was missing and why (e.g. "no Twitter
   today because the tool that reads X isn't installed").

Do NOT paste the markdown sections back. The `.md`/`.html` files hold the full
detail; this message is the human handoff. Keep it prose, warm, and skimmable.

Still mention where the files were saved (one line) and note `[RELEVANT]` items if any.

## Step 9: Deploy to S3 (optional — only if configured, skip with `--no-deploy`)

If the user configured a bucket (`deploy.s3` in `~/.no-more-fomo/config.yaml`, or a
`BUCKET` env var), publish the HTML as the very last step of the run so the digest
is readable anywhere:

```bash
BUCKET=<bucket> AWS_PROFILE=<profile> AWS_DEFAULT_REGION=<region> \
  bash /path/to/no-more-fomo/scripts/deploy-s3.sh
```

This syncs `~/no-more-fomo/*.html` to the S3 static-website bucket. Then include
today's live URL in the summary, e.g.
`http://<bucket>.s3-website-<region>.amazonaws.com/YYYY-MM-DD.html`.

Skip when `--no-deploy` or `--no-save`, or when no bucket is configured. If the
deploy fails, report the error but keep the run successful — the local files are
still generated.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Including all retweets | Only quote tweets with commentary |
| Sequential fetching | ALL fetches must be parallel |
| Reading only `text` on long posts | Check `note_tweet.text` first. `note_post` is the request field name. |
| Using `min_faves:` or `-filter:` in `search_posts_all` | MCP strips these operators. Use `-is:reply -is:retweet`, `sort_order: "relevancy"`, and `start_time`, then filter `public_metrics.like_count` client-side. |
| Omitting `entities` or `expansions` on native MCP calls | Use the field template in [references/x-source.md](x-source.md) for `entities.urls`, `includes.users`, and full `x.com/{username}/status/{id}` links. |
| Relying on `exclude: ["replies"]` alone | Also drop posts with `referenced_tweets[].type == "replied_to"` client-side. |
| Bursting above 30 calls/min with `--full` | Pace batches at 25 calls/min or fewer and wait for the next minute at `:00` UTC. |
| Omitting `--db` in the `twscrape` fallback | Always pass `--db "$HOME/accounts.db"`. See [references/x-source.md](x-source.md). |
| Items without reference links | Every item needs at least one `[link](URL)` |
| Highlights without links | 今日要点 MUST end with `\| [link](URL)` |
| Ignoring dedup | Same URL from Twitter + HN = one entry |
| Repeating yesterday's headlines | Read previous day's .md, exclude duplicates |

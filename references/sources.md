# Sources & Configuration

## Twitter — Tier 1: KOLs (Default, always fetched)

| Handle | Who | Focus | Count |
|--------|-----|-------|-------|
| @_akhaliq | AK | Papers, models, tools — highest signal/volume | 25 (max 50 via 2nd page if 25th in 24h) |
| @karpathy | Andrej Karpathy | Deep insights, tutorials, AI commentary | 25 |
| @dotey | Baoyu | Chinese AI community, translations, commentary | 25 |
| @bcherny | Boris Cherny | Claude Code core dev, coding agents | 25 |
| @oran_ge | OrangeAI | AI research, tools, commentary | 25 |
| @trq212 | Thariq | Claude Code core dev | 25 |
| @swyx | swyx | Latent Space host, AI engineering ecosystem | 25 |
| @emollick | Ethan Mollick | Wharton professor, AI adoption & impact | 25 |
| @drjimfan | Jim Fan | NVIDIA robotics/embodied AI research | 25 |
| @simonw | Simon Willison | LLM tooling, Datasette creator, pragmatic builder | 25 |
| @hardmaru | David Ha | Sakana AI CEO, creative AI research | 25 |
| @ylecun | Yann LeCun | Meta/NYU, AI theory debates, high signal | 25 |
| @Cursor | Cursor | AI-native code editor | 25 |
| @AnthropicAI | Anthropic | Claude, safety research | 25 |
| @OpenAI | OpenAI | GPT, API, product launches | 25 |
| @GoogleDeepMind | Google DeepMind | Models, research papers | 25 |

## Twitter — Tier 2: More Companies & Tools (on-demand via `--full`)

| Handle | Who | Focus |
|--------|-----|-------|
| @xai | xAI | Grok, compute infrastructure |
| @WindsurfAI | Windsurf | AI coding (Codeium) |
| @cognition | Cognition | Devin, autonomous coding agent |
| @replit | Replit | AI-native IDE & deployment |
| @huggingface | Hugging Face | Open-source models & datasets |
| @llama_index | LlamaIndex | RAG, AI agents for documents |

Users can also add any handle via arguments: `/no-more-fomo @someone`

See [references/x-source.md](x-source.md) for the legacy `cursor_ai` alias for `@Cursor` and rate-limit pacing.

## AI Lab Blogs

| Source | URL | Method |
|--------|-----|--------|
| DeepMind | `https://deepmind.google/blog/rss.xml` | Jina Reader |
| Anthropic | `https://www.anthropic.com/research` + `https://www.anthropic.com/news` | Jina Reader (no RSS) |
| OpenAI | `https://openai.com/blog/rss.xml` | Jina Reader |

## Tech Podcasts (RSS)

| Podcast | RSS Feed | Transcript Source | Focus |
|---------|----------|-------------------|-------|
| No Priors | `https://rss.art19.com/no-priors-ai` | YouTube subs | AI/ML/startups — top researcher interviews |
| Latent Space | `https://api.substack.com/feed/podcast/1084089.rss` | Substack post (embedded) | AI engineering deep dives |
| Dwarkesh Podcast | `https://apple.dwarkesh-podcast.workers.dev/feed.rss` | Substack post (embedded) | Long-form interviews with AI leaders |
| Training Data (Sequoia) | `https://feeds.megaphone.fm/trainingdata` | YouTube subs | AI/tech from Sequoia Capital |

**Transcript retrieval (Phase 2 — automatic, no flag needed):**

Primary method uses youtube-transcript:
```bash
# Step 1: Find YouTube URL for the episode
yt-dlp --flat-playlist "ytsearch1:PODCAST_NAME EPISODE_TITLE" --print url

# Step 2: Download transcript with chapters and speaker detection
bun ~/.claude/plugins/ljg-skills/.agents/skills/baoyu-youtube-transcript/scripts/main.ts VIDEO_URL \
  --chapters --speakers \
  --languages en,zh \
  --output-dir ~/no-more-fomo/.cache/pods
```

**Fallback chain** (if youtube-transcript fails or is not installed):
1. `yt-dlp --write-auto-sub --sub-lang en --skip-download` — auto-generated subtitles
2. `curl -s "https://r.jina.ai/POST_URL"` — Substack transcript (Latent Space, Dwarkesh)
3. Keep basic episode entry (title + description only)

## arxiv Papers (Topic-filtered)

Default topics (customizable via config):

| Topic | arxiv Query | Categories |
|-------|-------------|------------|
| AI Agents | `abs:"AI agent" OR abs:"LLM agent"` | cs.AI, cs.CL |
| Large Language Models | `abs:"large language model" OR abs:LLM` | cs.CL, cs.AI |

**arxiv API:**
```bash
curl -s "https://export.arxiv.org/api/query?search_query=cat:cs.AI+AND+abs:AI+agent&sortBy=submittedDate&sortOrder=descending&max_results=10"
```

**HuggingFace Daily Papers:**
```bash
curl -s "https://huggingface.co/api/daily_papers?limit=20"
```
Filter: `upvotes >= 3` (configurable via `min_hf_upvotes`).

**Merge logic:** Deduplicate by arxiv ID across both sources. If a paper appears in both, mark as high-signal.

## HackerNews

**Mode: `ai-only` (default) or `frontpage`** — controlled by `config.yaml` `hn.mode`.

- `ai-only`: Two searches via HN Algolia API, filtered to last 24h:
  1. `ai agent` — agent-specific stories
  2. `LLM OR GPT OR Claude OR Gemini` — broader AI coverage
- `frontpage`: Fetch top 30 stories from HN front page via `https://hacker-news.firebaseio.com/v0/topstories.json`, plus any `extra_queries`

Extra queries (from config) are always appended regardless of mode.

## General Tech (Optional, via config)

Non-AI tech community sources. Enabled when `general_tech.enabled: true` in config.

| Source | URL | Method | Notes |
|--------|-----|--------|-------|
| V2EX | `https://www.v2ex.com/` | Jina Reader | Chinese dev community, hot topics |
| V2EX Tech | `https://www.v2ex.com/?tab=tech` | Jina Reader | Tech-specific tab |
| Linux Today | `https://www.linuxtoday.com/` | Jina Reader | Linux news aggregator |
| LWN.net | `https://lwn.net/headlines/newrss` | RSS | In-depth Linux/open-source |

**Processing:**
- Fetch all sources in parallel alongside other categories
- Filter to last 24h (same as HN)
- Output as a separate `## General Tech` section in the digest, after AI sections
- Keep items concise: title + 1-line summary + link

## User Config (Optional)

Users can customize sources by creating `~/.no-more-fomo/config.yaml`. The skill merges this with defaults — users only specify what they want to change.

**Before fetching, always check if config exists:**
```bash
cat ~/.no-more-fomo/config.yaml 2>/dev/null
```

**Config format:**
```yaml
# ~/.no-more-fomo/config.yaml

twitter:                        # Primary: Grok Bot native X MCP; Fallback: local twscrape (see references/x-source.md)
  add:                          # Extra accounts to follow
    - handle: "@elonmusk"
      count: 15
  remove:                       # Accounts to skip from defaults
    - "@ylecun"
  tags:                         # Hashtags / topics to search (→ search "#tag")
    - query: "#LLM"
      min_faves: 50
    - query: "#AIagents"
  domains:                      # Posts linking these domains (→ search "url:domain")
    - domain: "arxiv.org"
      min_faves: 100
    - domain: "github.com"
      min_faves: 50

papers:
  topics:                       # arxiv topic searches
    - query: "AI agent"
      categories: ["cs.AI", "cs.CL"]
    - query: "large language model"
      categories: ["cs.CL", "cs.AI"]
  hf_daily: true
  min_hf_upvotes: 3

podcasts:
  add:
    - name: "Lex Fridman"
      rss: "https://lexfridman.com/feed/podcast/"
      transcript: youtube
  remove:
    - "Training Data"
  depth: full                   # full | none
  max_episodes: 3
  cache_dir: ~/no-more-fomo/.cache/pods

blogs:
  add:
    - name: "Meta AI"
      url: "https://ai.meta.com/blog/"
  remove: []

hn:
  extra_queries:
    - "robotics"

discovery:
  enabled: true
  max_per_topic: 3

deploy:
  s3:                           # Presence of a bucket enables the S3 deploy step
    bucket: "my-fomo-digests"   # S3 static-website bucket (required to deploy)
    profile: "fomo-deploy"      # Optional: scoped IAM profile (S3-only, one bucket)
    region: "us-east-1"         # Optional: bucket region

topic_search:
  enabled: true
  min_mentions: 2
  max_topics: 5

language: zh                    # zh | en
```

**Merge rules:**
- `add` items are appended to defaults
- `remove` items are excluded from defaults (match by handle or name)
- If no config file exists, use all defaults as-is
- Unspecified sections keep their defaults

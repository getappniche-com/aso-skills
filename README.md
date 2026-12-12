# GetAppNiche ASO Skills — App Store & Google Play Research for AI Agents (MCP)

**Ask your AI assistant which app niches make money, and get an answer built on
revenue, download, keyword and review data for 3.6M+ App Store and Google Play
apps, instead of a guess.**

Eight open-source [Agent Skills](https://github.com/getappniche-com/aso-skills/tree/main/skills)
for **Claude Code**, **Claude**, **Cursor**, **Codex**, **Windsurf**, **VS Code**,
**Gemini CLI** and any other Agent-Skills or MCP client. Each skill is a playbook,
not a prompt: when to use it, which data to pull, how to read the numbers, and the
exact table and recommendation to deliver. The data comes from the hosted
[GetAppNiche](https://getappniche.com) MCP server, refreshed daily
(1.1M+ iOS apps, 2.5M+ Google Play apps).

## Install in 30 seconds

**Claude Code**: skills plus data, two commands.

```bash
npx skills add getappniche-com/aso-skills
claude mcp add --transport http getappniche https://api.getappniche.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Your API key is at [app.getappniche.com](https://app.getappniche.com) → Settings →
API Keys. Only want some of the skills?
`npx skills add getappniche-com/aso-skills --skill keyword-research competitor-teardown`

**Claude (claude.ai and the desktop app)**: no key, no config file.
Open [GetAppNiche in Claude's connector directory](https://claude.ai/directory/connectors/getappniche),
click **Connect** and sign in to GetAppNiche. To add a skill as well, zip its
folder from [`skills/`](skills/) and upload it under Settings → Capabilities → Skills.

**Cursor**: copy the skills, then add the server to `~/.cursor/mcp.json`.

```bash
git clone https://github.com/getappniche-com/aso-skills.git
cp -r aso-skills/skills/* .cursor/skills/
```

```json
{
  "mcpServers": {
    "getappniche": {
      "url": "https://api.getappniche.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Other clients (ChatGPT, Codex CLI, Windsurf, VS Code, Gemini CLI, Zed, Cline,
Continue, JetBrains AI, Claude Desktop over stdio) have copy-paste setups at
**[getappniche.com/mcp](https://getappniche.com/mcp)**.

## What you get back

Three questions, three skills. The figures below are taken from GetAppNiche's
published research on the US App Store (linked under each example), the same data
the skills query. Answers are abridged.

### 1. "Is the habit-tracker niche saturated? Who actually makes money?"

`competitor-teardown` + `app-discovery`

> 1,715 App Store apps have "habit" in their name. 83 make $1,000+/month and 25
> make $10,000+.
>
> | App | Released | Revenue/mo | Downloads/mo | Rating (count) | New ratings, 30d |
> |---|---|---|---|---|---|
> | Grit: Daily Habit Tracker | May 2023 | $50K–$100K | 10K–25K | 4.78 (16,550) | 290 |
> | Atoms - from Atomic Habits | Feb 2024 | $50K–$100K | 2.5K–5K | 4.83 (10,852) | 77 |
> | Critique AI: Habit Tracker | Mar 2025 | $50K–$100K | 5K–10K | 4.73 (9,874) | 114 |
> | Life Reset: 66 Day Habit | Apr 2024 | $25K–$50K | 25K–50K | 4.71 (13,778) | 858 |
> | Habitify: Habit Tracker | Sep 2016 | $25K–$50K | 2.5K–5K | 4.59 (7,234) | 60 |
>
> **Verdict: not saturated, if you go narrow.** Four of the ten top earners launched
> in 2023 or later, and the newcomers each put one slice in the name (a 66-day
> reset, quitting a habit, one well-known book). **Study Life Reset first:** it
> added 858 ratings in 30 days, the pace of the niche's biggest app.

Source: [worked teardown, Dec 5, 2026](https://getappniche.com/guides/app-competitor-analysis).

### 2. "What do users of screen-time apps complain about?"

`review-mining`

> The 200 most recent US reviews of each app, 1–2★ reviews tagged:
>
> | App | 1–2★ in last 200 | Top complaint |
> |---|---|---|
> | Opal | 93 | Blocks that fail or freeze (48 of 93) |
> | one sec | 57 | Features moved behind the subscription (28 of 57) |
> | Freedom | 46 | Charged after cancelling a trial; lock mode is paid (25 of 46) |
> | BePresent | 23 | Charged for a full year when a trial ended (17 of 23) |
>
> **Fix first:** state the price before the trial starts, and make the block survive
> a phone update. Neither is a missing feature, and they are what these reviewers
> write about most.

Source: [screen-time teardown, Dec 5, 2026](https://getappniche.com/guides/app-competitor-analysis).

### 3. "How much does a typical meditation app make compared with a journaling app?"

`revenue-benchmark`

> | | Meditation | Journaling | Whole App Store |
> |---|---|---|---|
> | Apps tracked | 917 | 2,707 | 1,109,659 |
> | Make any revenue | 22.7% | 22.4% | 9.6% |
> | Make $1,000+/mo | 72 (7.9%) | 152 (5.6%) | 2.9% |
> | Median winner ($1K+/mo) | $4,217/mo | $2,578/mo | $4,050/mo |
> | Top 10% of earners | $11,509+/mo | $3,545+/mo | $8,289+/mo |
> | Median ratings of winners | 771 | 394 | 1,001 |
>
> **Realistic target:** both niches beat the store's odds. Meditation has the higher
> ceiling. Journaling has the softer incumbents (394 ratings to beat), so it is the
> easier door for a solo developer, as long as the app does something more specific
> than Apple's built-in Journal.

Sources: [meditation](https://getappniche.com/answers/how-much-do-meditation-apps-make)
and [journaling](https://getappniche.com/answers/how-much-do-journaling-apps-make)
app revenue, Dec 9, 2026.

## The skills

| Skill | What your agent learns to do |
|---|---|
| [`app-discovery`](skills/app-discovery/SKILL.md) | Scan a niche and shortlist the apps worth studying |
| [`keyword-research`](skills/keyword-research/SKILL.md) | Generate, score, and prioritize an ASO keyword strategy |
| [`metadata-optimization`](skills/metadata-optimization/SKILL.md) | Draft title/subtitle/keyword-field variants with exact char counts |
| [`competitor-teardown`](skills/competitor-teardown/SKILL.md) | Deep-dive named competitors: trajectory, monetization, weaknesses |
| [`growth-scan`](skills/growth-scan/SKILL.md) | Find risers and verify momentum with time-series, not snapshots |
| [`revenue-benchmark`](skills/revenue-benchmark/SKILL.md) | Map a niche's revenue distribution and realistic targets |
| [`review-mining`](skills/review-mining/SKILL.md) | Turn reviews into a prioritized product to-do list |
| [`research-brief`](skills/research-brief/SKILL.md) | Maintain a shared context brief the other skills build on |

[`SKILL.md`](SKILL.md) at the root routes any app-market question to the right one.

## More things to ask

- "Find App Store or Google Play apps making $10K–50K/mo with under 1,000 reviews."
- "Which Health & Fitness apps grew more than 20% in the last 30 days?"
- "Build a keyword strategy for my habit tracker in the US."
- "Compare 'daily planner', 'focus timer' and 'habit tracker' for ASO."
- "Is this app's growth real or a marketing spike? apple:284882215"
- "What changed in this competitor's store listing before it took off?"
- "Draft three title/subtitle variants for my meditation app."

## The MCP server

The hosted server at `https://api.getappniche.com/mcp` (Streamable HTTP) does the
fetching. Skills work without it, but then they reason from public store pages and
say so. Sign in from Claude or ChatGPT, or use an API key anywhere else. Every tool
is read-only.

| Tool | What the agent gets | Cost |
|---|---|---|
| `search_apps` | Search and filter apps by store, category, language, price model, rating, reviews, revenue, downloads, release and update dates, growth | 1 credit / row |
| `get_app_detail` | Full record for one app: `apple:284882215`, `google:com.duolingo`, or a store URL | 1 credit |
| `get_app_historicals` | Metric history: reviews, ratings, downloads, revenue | 1 credit |
| `get_app_timeline` | Listing change history: versions, price, icon and screenshot redesigns, renames | 1 credit |
| `get_app_countries` | One App Store app's revenue and downloads by country | 1 credit |
| `get_keyword_difficulty` | Popularity, difficulty, traffic and opportunity for one keyword | 10 credits |
| `batch_keyword_difficulty` | Up to 10 keywords in one call | 10 credits / keyword |
| `get_keyword_top_apps` | The apps a store's search shows for a keyword, in order, with revenue and downloads | 1 credit / row |
| `get_app_reviews` | Live App Store and Google Play reviews for **any** app, or enriched reviews of your tracked apps | 1 credit / row |
| `get_app_organic_videos` | Short videos (YouTube Shorts) made about an app, most viewed first | 1 credit / row |
| `get_supported_countries` | Store countries and what each covers | Free |

A Pro plan includes **5,000 credits a month**, and every tool result reports
`credits_charged`. Which skill calls which tool: [tools/REGISTRY.md](tools/REGISTRY.md).
The open-source stdio bridge and protocol layer:
[getappniche-com/mcp](https://github.com/getappniche-com/mcp).

## How an agent typically runs

1. `search_apps` turns the question into a candidate list: one focused call
   beats ten scattershot ones.
2. `get_app_detail` on the 5–8 apps that matter, before claiming any numbers.
3. `get_app_historicals` whenever the question is about time: growth, decline,
   spike vs. trend.
4. Keyword tools for anything ASO, `get_app_reviews` for anything users say.
5. The skill's output format: a table plus a recommendation, never a raw data dump.

## REST API quick reference

Prefer plain HTTP? The same data is served at `https://api.getappniche.com` with
the same API key and the same credit meter. The full OpenAPI spec is public at
[api.getappniche.com/api/v1/openapi.json](https://api.getappniche.com/api/v1/openapi.json).

| Route | Purpose | Cost |
|---|---|---|
| `GET /api/v1/apps` | Search & filter apps | 1 credit / row |
| `GET /api/v1/apps/{app_id}` | One app by `apple:<id>` / `google:<package>` | 1 credit |
| `GET /api/v1/keywords/difficulty` | Keyword analysis (`keyword`, `store`, `country`, `language`) | 10 credits |
| `GET /api/v1/reviews` | Enriched reviews for monitored apps | 1 credit / row |
| `GET /api/v1/reviews/live` | Live App Store & Google Play reviews for any app (`app_id`, `country`) | 1 credit / row |

```bash
# Top-grossing meditation apps
curl -s "https://api.getappniche.com/api/v1/apps?search=meditation&sort_by=revenue&limit=10" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Score a keyword
curl -s "https://api.getappniche.com/api/v1/keywords/difficulty?keyword=habit%20tracker&country=US" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Limits & errors:** 60 requests/minute per key. Out-of-credits returns a
structured error naming the top-up path (Settings at app.getappniche.com);
malformed requests return standard HTTP 4xx with a JSON `detail`; MCP tool errors
arrive as tool results, so agents can relay them verbatim.

## Updating

```bash
npx skills update
```

The hosted MCP server updates itself. New tools show up without reinstalling.

## Data notes

Revenue and download figures are **estimates** from the GetAppNiche data pipeline,
refreshed daily and built for comparing apps and sizing niches. App Store
estimates are for the US App Store (`get_app_countries` breaks one app down by
country); Google Play estimates are worldwide.

`get_app_reviews` reads live store reviews for **any** app when given an `app_id`,
which is what lets the competitor and review skills work without adding a monitor
first. Those rows carry no sentiment or topic labels (the agent clusters them);
apps monitored in your workspace return enriched rows instead. Google Play reviews
have no title.

## Contributing

Sharper workflows, better output formats and tighter guardrails are welcome: see
[CONTRIBUTING.md](CONTRIBUTING.md). If the skills saved you a research afternoon,
a star helps other app builders find them.

## License

[MIT](LICENSE): use them, fork them, adapt them to your own stack.
Built by [GetAppNiche](https://getappniche.com) ·
X [@getappniche](https://x.com/getappniche) ·
[LinkedIn](https://www.linkedin.com/company/getappniche)

# CLAUDE.md — Reddit 全球雷达 (Jul.pub)

## Project Overview

**Reddit 全球雷达** ("Reddit Global Radar") is a single-page web application that helps Chinese-speaking users break through information barriers and discover underreported global topics through Reddit analysis and Claude AI-powered insights.

**Tagline:** 打破语言壁垒，发现你不知道自己不知道的世界  
("Break language barriers, discover what you don't know you don't know")

## Repository Structure

The entire application is a single file:

```
Jul.pub/
├── CLAUDE.md       ← this file
└── index.html      ← complete application (HTML + CSS + JS, ~785 lines)
```

There are no package managers, build tools, dependencies, tests, or CI/CD pipelines. Open `index.html` directly in any modern browser.

## Architecture

`index.html` is structured in three sections:

1. **CSS** (lines 9–134): All styles, using CSS custom properties for theming
2. **HTML** (lines 136–274): Semantic markup for all UI components
3. **JavaScript** (lines 276–783): All application logic, organized by module comments

### JavaScript Module Layout

```
CONFIG       → region/subreddit mappings (DAILY_REGIONS, RADAR_REGIONS)
STATE        → cache object, hotData, load flags
API KEY      → saveKey(), skipKey(), updateKeyUI()
CLAUDE API   → claude(), toRedditTerms(), batchSummarize(), findBlindSpots()
REDDIT API   → redditFetch(), subHot(), redditSearch()
ARCTIC SHIFT → arcticSearch(), arcticCount()
MODULE RADAR → loadRadar(), renderBlindSpots(), renderRadarDetail()
MODULE DAILY → loadDailyHot(), filterHot(), renderPostList()
MODULE SEARCH→ doSearch()
MODULE HISTORY→ syncYears(), doHistory()
MODULE TRENDS→ doTrends(), drawChart()
TAB SWITCH   → switchTab()
UTILS        → esc(), fmt(), ago(), sleep(), setStatus()
BOOT/INIT    → boot(), startup guard
```

## External APIs

| API | Purpose | Auth |
|-----|---------|------|
| `https://www.reddit.com/r/{sub}/hot.json` | Fetch hot posts by subreddit | None (public) |
| `https://www.reddit.com/search.json` | Search Reddit posts | None (public) |
| `https://api.anthropic.com/v1/messages` | Claude AI (summaries, translation, blind-spot analysis) | `x-api-key` header (stored in localStorage as `rr_api_key`) |
| `https://arctic-shift.photon-reddit.com/api/posts/search` | Historical Reddit archive (2005–present) | None (public) |
| `https://fonts.googleapis.com` | Noto Serif SC font | None |

**Important:** The Anthropic API is called directly from the browser using the `anthropic-dangerous-direct-browser-access: true` header. This is intentional — the app has no backend.

## UI Structure

Five tabs, all rendered client-side:

- **📰 今日热点** (`pane-hotspot`): Default view; AI blind-spot cards + hot posts with region filter tabs
- **🔴 地区雷达** (`pane-radar`): Detailed regional breakdown; lazy-loaded on first tab switch
- **📅 历史回溯** (`pane-history`): Year-range sliders + Arctic Shift search
- **📈 话题趋势** (`pane-trends`): Canvas chart, 2010–2026 post count and avg score
- **🔍 搜索结果** (`pane-search`): Shown only after a search; hidden by default

## Design System

All colors are CSS custom properties on `:root`:

```css
--bg: #0d1117        /* page background (GitHub dark) */
--bg-card: #161b22   /* card/panel background */
--bg-hover: #21262d  /* hover state */
--red: #f78166       /* accent: warnings, blind-spot tags, upvote scores */
--blue: #58a6ff      /* accent: links, active states, primary buttons */
--green: #3fb950     /* status dot */
--text: #e6edf3      /* primary text */
--muted: #8b949e     /* secondary text, placeholders */
--border: #30363d    /* borders */
--r: 8px             /* border-radius */
```

Typography: `-apple-system, BlinkMacSystemFont, 'Segoe UI'` for body; `'Noto Serif SC'` for headings and card titles.

Responsive breakpoint: `700px` (shows tagline on wider screens).

## Key Conventions

### Security: HTML Escaping
**Always use `esc(str)` before inserting any external data into innerHTML.** This is the only XSS protection. Never bypass it.

```js
function esc(s){
  return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}
```

### Caching
`redditFetch(path)` caches by URL in the `cache` object. Arctic Shift calls are not cached. Module-level flags (`radarLoaded`, `hotLoaded`) prevent duplicate fetches.

### Rate-limit Handling
Reddit API calls retry up to 3 times with exponential backoff on 429 responses. Always go through `redditFetch()`, never call `fetch()` for Reddit directly.

### Claude API Calls
Use the `claude(system, user, maxT)` wrapper. It throws if `API_KEY` is empty — callers must guard with `if(!API_KEY)` or handle the error. Default `maxT` is 1000 tokens; batch operations use 2000.

### Claude Model
The app currently calls `claude-sonnet-4-6`. If updating, use the latest model ID from `claude-api` skill or Anthropic docs. Do not hardcode a deprecated model.

### State Updates
Use `setStatus(text)` for all status bar updates. Keep messages short (fits one line, ~80 chars).

### Number Formatting
Use `fmt(n)` for scores/counts (converts ≥1000 to `1.2k` format) and `ago(timestamp_utc)` for relative time.

## Data Flow

**Boot sequence** (parallel):
1. `loadRadar()` → fetches subreddits in batches of 3 → renders radar detail → calls `findBlindSpots()` → renders blind spot cards
2. `loadDailyHot()` → fetches all DAILY_REGIONS → calls `batchSummarize()` if API key present → renders post list

**Search flow:**
1. `doSearch()` → `toRedditTerms(zh)` (Claude, if key present) → `redditSearch()` for each term → deduplicate with `Set` → `batchSummarize()` → sort by stars then score → render

**History flow:**
1. `doHistory()` → `toRedditTerms()` if Chinese input → `arcticSearch(q, fromY, toY)` → `batchSummarize()` → render

**Trends flow:**
1. `doTrends()` → `toRedditTerms()` if Chinese input → parallel `arcticCount(q, year)` for 2010–2026 → `drawChart(pts)`

## Subreddit Configuration

**DAILY_REGIONS** — 9 regions with 1–4 subreddits each, used for Today's Hot tab:
- `general`, `culture`, `northam`, `europe`, `asia`, `oceania`, `mideast`, `africa`, `latam`

**RADAR_REGIONS** — 8 regions with 3 subreddits each, used for Regional Radar tab:
- `northam`, `southasia`, `seasia`, `eastasia`, `mideast`, `africa`, `latam`, `oceania`

To add coverage: extend these config objects. Each sub is fetched with `subHot(sub, n)`.

## Development Guidelines

**No build step.** Edit `index.html` directly. Refresh the browser to see changes.

**Testing:** Manual testing only. Open in browser, verify each tab. No unit tests exist and none should be added unless the project grows significantly in complexity.

**Editing the file:** The three sections (style, HTML, script) are delimited by comments. Keep new CSS inside `<style>`, new markup inside `<main>` or the relevant pane, and new JS inside `<script>` in the correct module section.

**Adding a new tab:**
1. Add `<div id="pane-{name}" class="tab-pane">` inside `<main>`
2. Add a `<button class="tab-btn">` inside `<nav class="tabs-nav">`
3. Add module logic in the script section following existing patterns
4. Call the loader from `switchTab()` or `boot()` as appropriate

**Avoid:**
- Adding `npm`, bundlers, or transpilers — the zero-dependency nature is intentional
- External JS libraries or CDN scripts — keeps the app portable and offline-capable (except for fonts/APIs)
- Inline `style=""` for colors — use CSS variables instead
- Raw `innerHTML` with unsanitized external data — always use `esc()`
- Hardcoded pixel values for colors — use `var(--color-name)`

## Deployment

Serve `index.html` as a static file from any host (GitHub Pages, Netlify, Vercel, nginx, etc.). No server-side code, no environment variables, no build output. The Anthropic API key is entered by the user at runtime and stored in their browser's `localStorage`.

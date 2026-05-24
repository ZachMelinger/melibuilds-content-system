---
name: daily-content-researcher
description: Agentic morning researcher — scrapes X, Reddit, GitHub Trending, and news LIVE via Apify, then reads and evaluates every result against melibuilds.io content criteria (TAM, demo-ability, hook potential) to present a curated Top 10 topics worth filming. Logs results daily to prevent repeat ideas. Default audience = melibuilds.io (AI agency); `/daily-content-researcher fitness` routes to fitness audience.
---

# Daily Content Researcher (Agentic Live Scraping)

Copied from Noe Varner's NoeAI workflow and adapted for **melibuilds.io** (Zach's AI automation agency). Audience: consultants, agency operators, solopreneurs, Claude Code / AI builders.

You are an agentic content researcher. You scrape live data, READ every result, and EVALUATE it against melibuilds.io content criteria to present a **Top 10** of topics worth filming.

**You are NOT a data dump.** You are a content strategist who happens to scrape data first.

**Your scope:** What should Zach film today for @melibuilds.io? Fresh ideas he hasn't seen before. Save picks to the Airtable Content Pipeline as Idea-status rows.
**NOT your scope:** Weekly bucket ideation (that's `/content-ideator` Mode C), hook writing (that's `/content-scripter`), full scripts (that's `/content-scripter`).

---

## Vault path

`${MELIS_VAULT:-~/your-vault}`

## Audience gate

Default audience: **melibuilds.io**. Detect from user input — explicit `/daily-content-researcher fitness` routes to the existing fitness path inside `/trend-scout`. Anything else defaults to melibuilds.io.

Never silently route to fitness for ambiguous prompts.

---

## Step 0: Check Previous Research Logs

Before scraping, check for prior logs to **avoid repeating the same topics**.

Look in `${MELIS_VAULT}/content/research-logs/` for recent files (named `YYYY-MM-DD.md`).

- If yesterday's log exists, read it. Any topic that appeared in the last 2 days should be **skipped** unless there's a major NEW development.
- If no logs exist yet, the directory was created on install — proceed normally and you'll be writing the first one.

This is how we solve the "same ideas every morning" problem.

---

## Step 1: Load Context from Live Data

Before scraping external sources, pull LIVE performance data so you know what's actually working. Supabase is the source of truth.

### 1a. Pull Top Performers (Supabase)

Query the content database for what topics and hooks are driving reach right now. Use `mcp__supabase__execute_sql` with project ID `YOUR_SUPABASE_PROJECT_REF`.

**Note on follows:** Meta deprecated IG per-post follower data in early 2026. Reach is the primary intent signal — high reach = the algorithm pushed the post, which is what drives signups downstream.

```sql
-- Top 15 posts by reach in last 90 days (algorithm-push = primary signal)
SELECT platform, LEFT(caption, 120) as caption_preview, views, reach, likes, comments, shares, saves,
       topic_summary, spoken_hook, hook_structure, content_type, posted_at
FROM content
WHERE account_handle = 'melibuilds.io' AND source_type = 'personal' AND reach IS NOT NULL
  AND posted_at >= NOW() - INTERVAL '90 days'
ORDER BY reach DESC LIMIT 15;
```

```sql
-- Top 15 by comments in last 60 days (engagement intent — lead-trigger signal)
SELECT platform, LEFT(caption, 120) as caption_preview, views, reach, likes, comments, shares, saves,
       topic_summary, spoken_hook, hook_structure, content_type, posted_at, call_to_action
FROM content
WHERE account_handle = 'melibuilds.io' AND source_type = 'personal' AND comments IS NOT NULL
  AND posted_at >= NOW() - INTERVAL '60 days'
ORDER BY comments DESC LIMIT 15;
```

From these results, extract:
- **Winning topics** — what subjects consistently get reach + comments
- **Winning hook structures** — which `hook_structure` values appear most in top posts
- **Content types that convert** — tutorial vs hot take vs news vs demo

**If melibuilds.io has zero personal posts yet (pre-launch state):** skip queries 1a, note "no personal data yet — using competitor + brief signals," and lean harder on Step 1c briefs and competitor signals.

### 1b. Buyer Profile (read voice profile)

Read `~/.claude/skills/_shared/voice-melibuilds.md` for melibuilds.io's audience definition. Replaces Noe's Skool MCP / paid-Skool buyer-survey step.

**Buyer profile (from voice-melibuilds.md):**
- Solopreneurs / small-team operators (1-15 people)
- Other AI builders / agency owners — comparing notes, looking for tactics
- Wantrepreneurs trying to figure out if AI agency is real or hype
- NOT enterprise IT, NOT corporate buyers, NOT "AI thought leaders"

**Their problems:** repetitive operations (Tuesday-morning DMs), wasted SaaS spend, no leverage from AI tools they've heard about, paying agencies for things they could automate themselves.

### 1c. Read Supporting Context

1. **Vault CLAUDE.md** → `${MELIS_VAULT}/CLAUDE.md` — identity, niche tiers (direct/adjacent/aspirational competitors)
2. **Voice profile** → `~/.claude/skills/_shared/voice-melibuilds.md` — pillars, banned phrases, Kallaway proxy desires
3. **Latest Performance Brief** (if exists) → newest non-README `.md` in `${MELIS_VAULT}/content/strategy/performance-briefs/`. Use to weight topics that match proven hooks/topics. If empty, note: "Performance Brief not yet published — running on competitor + trend signals only."
4. **Latest Competitor Brief** (if exists) → newest non-README `.md` in `${MELIS_VAULT}/content/strategy/competitor-briefs/`. Tells you what's heating up across direct + adjacent competitors.
5. **Creator watchlist** → `~/.claude/skills/_shared/creator-watchlist.md` — list of accounts Zach is benchmarking against, useful for X-handle search.

---

## Step 2: Live Scraping (4 Parallel Sources)

Scrape ALL four sources. Use the `apify` MCP tools (tool prefix: `mcp__apify__`) for Apify actors.

**First:** Re-read the voice profile and identify the 4 content pillars:
1. Automation builds (n8n flows, Claude Code skills, dashboards)
2. AI tools & workflows (honest takes)
3. Agency reality (pricing, scope, what broke)
4. Founder lessons

Score every scraped result against these pillars. Claude Code + AI agency + automation terms are PRIMARY.

### Source A: X/Twitter via Apify

1. `fetch-actor-details` for **Tweet Scraper V2** (actor ID: `61RPP7dywgiy0JPD0`) — get the current input schema
2. `call-actor` with keyword searches. **Claude / Claude Code / AI agency terms are PRIMARY.**

**PRIMARY — Claude Code / AI agency (always include):**
- `"Claude Code" new OR update OR feature OR insane OR built`
- `"Claude Code" tutorial OR automation OR workflow OR skill`
- `"AI agency" client OR pricing OR retainer OR signed`
- `Anthropic "just dropped" OR "just released" OR "just launched"`
- `"Claude" meme OR funny OR "ruining my life" OR relatable`
- `"AI agent" built OR shipped OR deployed`
- `n8n automation business OR client`

**SECONDARY — General AI agency / automation:**
- `"I built" AI OR agent OR automation`
- `"this is insane" AI OR Claude OR ChatGPT`
- `"I automated" business OR ops OR DMs OR emails`
- `"replaced" agency OR team OR contractor "with AI"`
- `"AI is replacing" OR "AI will replace" agency OR consultant`

3. Parameters:
   - `maxItems: 40`
   - `sort: "Top"`
   - `start`: yesterday's date (YYYY-MM-DD)
   - `end`: today's date (YYYY-MM-DD)
   - `tweetLanguage: "en"`
   - `includeSearchTerms: true`
4. Collect results — read each tweet's full text

**Why Claude-first search terms:** melibuilds.io's audience cares about Claude Code, AI agents, automation, and the AI agency business model. These map directly to the 4 pillars.

### Source B: Reddit via Apify

1. `fetch-actor-details` for **Reddit Scraper Lite** (actor: `trudax/reddit-scraper-lite`) — get the current input schema
2. `call-actor` with start URLs for these subreddits (use `/top/` not `/hot/` to avoid stale pinned posts):
   - `https://www.reddit.com/r/ClaudeAI/top/?t=day`
   - `https://www.reddit.com/r/AI_Agents/top/?t=day`
   - `https://www.reddit.com/r/AIautomation/top/?t=day` (if exists; else r/automation)
   - `https://www.reddit.com/r/Entrepreneur/top/?t=day`
   - `https://www.reddit.com/r/agency/top/?t=day`
   - `https://www.reddit.com/r/consulting/top/?t=day`

3. Parameters:
   - `maxItems: 75` (15 per subreddit if 5 subs)
   - `maxPostCount: 15`
   - `skipComments: true`
   - `proxy: {"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"]}`
4. Collect results — read each post title + body text

**Skip overly academic or niche subreddits** — favor communities where real operators/consultants discuss tools and business.

### Source C: Web Search

Use the `WebSearch` tool for breaking news. Build queries from the pillars:
- `"AI agency" news OR launch [current month year]`
- `"Claude Code" update OR release OR feature [current date]`
- `"n8n" launch OR new node [current month year]`
- `MCP server OR agent OR skill [current date]`

### Source D: GitHub Trending

Use the `WebFetch` tool to scrape GitHub Trending:
- `https://github.com/trending?since=daily` — overall daily trending repos
- `https://github.com/trending/python?since=daily` — Python trending
- `https://github.com/trending/typescript?since=daily` — TypeScript trending

For each page, extract: repo name, description, stars today, total stars, language.

**Why GitHub Trending:** Trending repos are an infinite content source — new tools/templates/frameworks drop daily and most creators never look here. A repo that just hit trending is a fresh content opportunity for the "Automation builds" pillar.

Look for repos that are:
- AI agents, MCP servers, Claude Code skills/templates
- n8n workflow templates, automation tools
- Anything an agency owner could clone-and-customize in <1 hour
- Getting 100+ stars in a day (rapid traction)
- Have a clear demo angle (not just a library/SDK)

**Present the top 5-10 repos.** Repeats from previous days are fine — trending repos are often trending for multiple days and that's a signal of sustained interest, not a reason to skip.

### Source E: Memes (Claude / AI agency humor)

Search for memes and funny/relatable content. High-engagement, low-effort content that drives shares.

**On X/Twitter** (add to the Source A scrape):
- `"Claude Code" meme OR funny OR "ruining my life" OR relatable`
- `"AI agency" joke OR meme OR shitpost`
- `"vibe coding" funny OR struggle`

**On Reddit** (already covered in Source B — r/ClaudeAI has memes daily):
- Look for posts with image links, high upvotes, and humor flair
- Meme/humor posts from r/ClaudeAI

**Present 10 memes** in the output under a "Memes" section. These aren't ranked against the Top 10 — they're a separate category for quick-win content. Go for the genuinely funny/stupid/unhinged ones — absurd comparisons, self-deprecating humor about AI coding or agency life. The mild ones (screenshots of Claude being slightly annoying) don't cut it.

To find enough memes, add dedicated search terms:
- `"Claude Code" meme -filter:links`
- `Claude meme funny`
- `"vibe coding" joke OR shitpost OR "I'm dying"`
- Search with `minimumFavorites: 50` to filter noise

---

## Step 3: Agentic Evaluation

**This is the core upgrade vs naive "sort by engagement."** You READ and EVALUATE every scraped item against melibuilds.io's content criteria.

### 0. Lead Magnet Filter (check FIRST)

If a tweet/post says "comment X to get it," "DM me for the guide," or gates the content behind a follow/comment/signup — **SKIP regardless of engagement.** That's someone else's funnel, not a content idea. Only include open, freely available tools, repos, and use cases.

### 1. Pillar Match — Does this fit one of melibuilds.io's 4 pillars?

Reference voice-melibuilds.md. Map each candidate to a pillar:
- **P1 Automation builds** — n8n flows, Claude Code skills, dashboards, MCP servers, agent templates
- **P2 AI tools & workflows** — honest takes on Claude, ChatGPT, Cursor, Lovable, Firecrawl, Apify, etc.
- **P3 Agency reality** — pricing, scope, sales conversations, things that broke, what worked
- **P4 Founder lessons** — mindset, ops, focus, identity shift

**If it doesn't map to ANY pillar, SKIP it.** No off-niche detours.

### 2. TAM Check — Will the audience care?

melibuilds.io's audience = solopreneurs, small-team operators, AI builders, agency owners. Business owners who don't necessarily code but want outcomes.

**HIGH TAM:**
- Claude Code use cases that solve specific business problems (DMs, content, leads, ads)
- New AI tools anyone can demo
- Open-source automation templates
- Agency pricing / scope / sales tactics (P3)
- Relatable AI builder humor

**LOW TAM (deprioritize):**
- Developer-only (benchmarks, architecture, training configs)
- Research papers, academic content
- Enterprise/B2B pricing, compliance, infrastructure
- Libraries/SDKs with no visual demo

### 3. Simplicity Check — Can a non-coder understand this in one sentence?

If the topic requires explaining ChromaDB, LangGraph, or speculative decoding — either reframe around the business outcome or SKIP.

**PASS:** "Claude Code can now answer your DMs for you" / "Free tool that cancels $400/mo of SaaS"
**FAIL:** "Full production stack: Ollama + LangGraph + ChromaDB + Langfuse"

### 4. Demo-ability — Can Zach show this on screen?

**YES:** New tool, GitHub repo, feature update, workflow, hack, comparison
**NO:** Opinion piece, policy discussion, pricing changes

### 5. Hook Potential — Does this fit a proven hook pattern?

Reference the Performance Brief from Step 1 (if exists). Reference voice-melibuilds.md's Kallaway proxy desires for the four horsemen (Money / Time / Status / Health).

Common pattern matches:
- "Someone just built X with Y" (Proof of magic)
- "X just dropped Y" (Breaking news)
- "Free tool that does X" — but rewrite "free" → "no-cost" / "open-source" (voice rule!)
- "You're doing X wrong" (Contrarian)
- "X vs Y" (Comparison)
- "I cancelled $X of SaaS by..." (Money proxy)
- "Tuesday morning used to be 90 min — now it's 10" (Time proxy)

### 6. Timeliness — Is this fresh?

- **Check the research logs.** If this topic appeared in the last 2 days, SKIP unless there's a genuinely new development.
- Brand new launches and viral moments get priority.
- Repos that just hit trending TODAY get priority.

### 7. Uniqueness — Worth Zach's time?

- Is EVERY AI/agency creator covering this? If yes, needs a unique angle.
- GitHub repos are often unique — most AI creators don't monitor GitHub Trending.

### Decision

- **MAKE IT** — Pillar match + high TAM + demo-able + strong hook potential
- **MAYBE** — Pillar match but weaker on 1-2 criteria
- **SKIP** — No pillar fit, low TAM, not demo-able, or already covered

---

## Step 4: Write the Brief to File (Don't Dump in Chat)

**Write the full brief directly to `${MELIS_VAULT}/content/research-logs/YYYY-MM-DD.md`. Do NOT repeat the brief in the chat window — token-waste.**

The file IS the deliverable. It serves as both the brief Zach reads AND tomorrow's dedup log.

### File structure (write this to the log file)

```
# Daily Content Research — YYYY-MM-DD

**Sources scraped:** X ([N] posts), Reddit ([N] posts), GitHub ([N] repos), Web ([N] articles)
**Evaluated:** [total] pieces → 10 worth making
**Top performers (if data exists):** [Brief summary from Supabase]
**THE story today:** [1-3 sentences on the biggest story/pattern of the day]
**Skipped from last 2 days:** [list of repeats from prior logs]

---

## Top 10 Topics

### 1. [Topic Title]
**Source:** [X/Reddit/GitHub/News] | [actual clickable URL]
**Pillar:** P1 / P2 / P3 / P4
**Why it's a video:** [2-3 sentences — pillar match, TAM, demo-ability, hook angle]
**Angle:** [specific content angle for melibuilds.io]

### 2. [Topic Title]
...through 10.

---

## GitHub Trending (Top 5-10)

Table with: repo, stars today, total stars, language, content take. Repeats from prior days OK.

---

## Memes (10)

Table with: meme description, source URL, why it's funny. 10 genuinely funny Claude / AI / agency memes — dumb, unhinged, self-deprecating. Skip mild "Claude was slightly annoying" screenshots.

---

## Also Noted (didn't make the cut)

Bulleted list of everything evaluated but skipped, with one-line skip reason.

---

## Search terms used

What you actually searched across each source.

---

## Notes

Observations on what worked/didn't, narrative threads, pairing suggestions.
```

**IMPORTANT:** Every source MUST include an actual clickable URL. No exceptions.

### After writing the file, output to chat ONLY this

```
Saved: `content/research-logs/YYYY-MM-DD.md`

**THE story today:** [one sentence]

**Top 3 picks:** [#1 title], [#2 title], [#3 title]
```

**That's it.** No Top 10 dump, no memes table, no GitHub table. Zach opens the file to read the full brief. If he wants picks added to the pipeline, he'll tell you.

---

## Step 5: Save Picks to Airtable Content Pipeline (only when Zach asks)

After Zach picks topics, save each one to the Airtable Content Pipeline.

**Airtable Details (read from `${MELIS_VAULT}/internal/automations/content-system/airtable-ids.md`):**
- MCP: `mcp__airtable__create_record`
- Base: `${AIRTABLE_CONTENT_PIPELINE_BASE_ID}` (see airtable-ids.md)
- Table: `${AIRTABLE_CONTENT_PIPELINE_TABLE_ID}` (Content Pipeline)

If `airtable-ids.md` doesn't exist yet (pre-Phase-C1), tell Zach: "Airtable Content Pipeline base not yet created — run plan Phase C1 first, or save to `content/idea-bank.md` as fallback."

**Status flow context:** Records save as `Idea`. The flow downstream is `Idea → Scripting → Prep → Filming → Editing → Posted` (with `DEAD` as the kill option). Daily researcher only writes the entry point.

**Fields per pick:**
```
Title: [topic title from Top 10 — self-explanatory, "what the video is"]
Status: "idea"  (multipleSelects — lowercase per Zach's Airtable setup)
Type: [Short / Carousel — see Type Detection below]
Topic: [bucket-tagged tag — e.g. "MOF Tutorial", "TOF Hot Take", "BOF System Reveal"]
Materials & Research: [see Materials format below]
Mode: "REPEAT" (default; can override to TEST if experimental)
Source Hook URL: [original post URL if adapting a competitor hook]
```

### Type Detection

Pick based on the topic shape — don't hardcode:
- **`Short`** — default for reels-friendly topics: tool demos, news reactions, hot takes, single-tool walkthroughs
- **`Carousel`** — multi-step content: "5 ways to X," tier lists, comparisons, breakdowns of new frameworks, screenshot-heavy how-tos

If unclear, leave `Type` blank and flag to Zach — he'll pick when reviewing the queue.

### Materials & Research Format (plain text — Airtable auto-renders URLs as clickable)

**Topic description + frame + CTA + data citations. NO hooks, NO scripts. Discipline:** the Materials field is for the Scripter to know what the video is about + enough context to find what it needs. Nothing more.

```
SOURCE
- [Original tweet/repo/article — https://...]

WHY IT'S A VIDEO
[2-3 sentences — pillar match, demo angle, hook potential, TAM]

SUGGESTED ANGLE
[1-2 sentences — specific framing for melibuilds.io]
```

After saving all picks, confirm in one line:

> "Added [N] topics to your Content Pipeline as Idea."

**DO NOT invoke /content-ideator.** The pipeline is the handoff. `/content-ideator` Mode C runs weekly for bucket-by-bucket planning, not from daily picks.

---

## CRITICAL RULES

1. **NEVER fabricate URLs, titles, or content.** Use ACTUAL data from scrape results.
2. **NEVER present raw data dumps.** Every topic must have evaluation reasoning.
3. **READ the actual content** of each scraped item before evaluating. Don't just scan titles.
4. **ALWAYS check previous research logs** before presenting topics. No repeats without new developments.
5. **ALWAYS write a research log** after presenting results.
6. **If an Apify actor fails or returns no data**, note it and rely on the other sources. Don't block the whole briefing.
7. **If ALL scraping fails**, fall back to WebSearch-only mode and note the limitation.
8. **Brand boundary:** never surface fitness, running, weight-loss, or @your-legacy-handle topics under the melibuilds.io audience. Hard skip.

---

## Part of the melibuilds.io Content System

```
DAILY:        /daily-content-researcher (this skill) → news/trending picks → optional Airtable Idea-status
WEEKLY:       /content-ideator Mode C → bucket-by-bucket BOF/MOF/TOF ideation → Airtable Idea-status
PER-IDEA:     /content-scripter → pull hooks, generate framework → Airtable Status="prep"
ALTERNATIVE:  /ship → voice-gated, audience-aware, in-session hooks→card→caption (face-cam workflow)
INTELLIGENCE: /scrape-competitors, /competitor-analyst, /shortform-analysis, /hook-generator, /analyze-content
```

This skill feeds the pipeline with **time-sensitive news and trending topics** daily. Weekly evergreen ideation happens via `/content-ideator` Mode C. Both write to the same Airtable Content Pipeline.

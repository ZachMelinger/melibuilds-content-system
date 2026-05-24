---
name: content-system
description: Top-level coordinator for melibuilds.io content workflow — the Zach-native content OS. Two modes — (1) smart routing where natural-language args like '/content-system make a video', '/content-system make a carousel', '/content-system fill my pipeline', '/content-system analyze my last post' map directly to the right phase coordinator; (2) full chain where bare `/content-system` walks Noe's 10-stage content loop in order (research → analyze-own → analyze-competitors → topic → ideas → angles → pick → build → film/post → analyze). Use this skill whenever Zach starts a content session, says '/content-system', 'run my content system', 'walk me through making content today', 'content session', 'let's make content', 'help me make a video', 'make a carousel', or any general content-work intent without specifying which phase. MAKE SURE TO INVOKE this skill as the default front door for any melibuilds.io content work — even if Zach jumps straight to '/ship', '/content-pipeline', or carousel habits, route through /content-system so the operating principle holds. Imported skill packs (Noe Varner, Chase AI, Corey Haines marketing skills, `compound-engineering:*`, `fullstack-dev-skills:*`, etc.) are REFERENCE MATERIAL ONLY — never invoke them as primary content commands from this orchestrator.
---

# /content-system — Melibuilds Content OS Front Door

**Operating principle:** Imported skills are reference material. Zach-native skills are the operating system. This skill is the front door — it routes to Zach-native phase coordinators only.

This skill is the single entry point for melibuilds.io content work. It either (a) routes Zach's natural-language intent to the right phase coordinator, or (b) walks the full content loop in order. The phase coordinators it calls are all Zach-native skills following `governance/operating/content-workflow.md` (v1.4+).

---

## Mode A — Smart routing

When Zach invokes `/content-system <natural-language-args>`, map the intent to a phase coordinator. Match by the closest phrase or keyword:

| Intent phrase | Routes to | Phase |
|---|---|---|
| "fill my pipeline" / "find ideas" / "ideate" / "stockpile content" / "feed the inbox" | `/content-pipeline` (Pass 2 alias: `/content-ideation`) | 1 IDEATE |
| "make a video" / "build a script" / "concept card" / "build today's video" / "let's ship" / "build the script" / "/ship" / "/ship fitness" / "/ship melibuilds" (old habit aliases) | `/content-builder` | 3 BUILD |
| "make a carousel" / "daily carousel" / "carousel script" / "carousel brief" / "turn this into a carousel" / "/carousel-system" | `/carousel-system` | Carousel |
| "analyze my last post" / "ingest the video" / "Supabase ingest" / "per-post analysis" | `/analyze-content` (Pass 2 alias: `/content-analysis`) | 6 ANALYZE (per-post) |
| "weekly review" / "performance brief" / "what's working" / "what's been working" | `/shortform-analysis` | 6 ANALYZE (weekly) |
| "competitor brief" / "what are competitors doing" / "competitor scan" | `/competitor-analyst` | 6 ANALYZE (competitor) |
| "what's trending today" / "research today" / "topic scan" / "daily trends" | `/daily-content-researcher` | 1a RESEARCH |

If the args don't match any row, fall through to Mode B (start the full chain).

If the args match multiple rows ambiguously, ask Zach one clarifying question before routing — don't guess.

**Audience routing:** `/content-system fitness <args>` passes `fitness` to whichever sub-skill is called. Default audience is melibuilds.io.

---

## Mode B — Full chain (Noe's 10-stage content loop)

Bare `/content-system` (no args) enters the full chain. Walk the stages in order. At each handoff, present the current stage's output and ask Zach to confirm or adjust before moving to the next stage. The human stays in the loop — don't auto-chain without permission.

### Stage 1 — Research what's happening now
Invoke `/daily-content-researcher`. It scans X, Reddit, GitHub Trending, news against melibuilds.io criteria and writes a research log to `content/research-logs/YYYY-MM-DD.md`. Return Top 10 topics with brief rationale.

→ Hand off to Stage 2 with the Top 10.

### Stage 2 — Analyze what's working in my own content
Read the latest Performance Brief at `content/strategy/performance-briefs/` (newest non-README `.md` file). If none exists, state "Pre-launch state — no Performance Brief yet, Stage 2 skipped. Falling back to Competitor Brief + FYP references only." Skip to Stage 3.

If brief exists, surface: top 3 hook structures, top 3 topics by view, top 3 visual formats, any "stop doing" warnings.

### Stage 3 — Analyze competitors
Read the latest Competitor Brief at `content/strategy/competitor-briefs/` (newest non-README `.md`). If stale (>7 days old) or missing, invoke `/competitor-analyst` to regenerate from Supabase `competitor_content`.

Surface: top competitor hooks last week, formats outperforming, gaps where competitors win that Zach hasn't tested.

### Stage 4 — Generate topics from signals
Cross-reference Stages 1-3. Surface 3-5 candidate topics worth filming today, each with a 1-line rationale citing which signal supports it (FYP trend, own data, competitor gap). Ask Zach to pick 1+ topic to drill into.

### Stage 5 — Turn topic into 5 ideas
For each picked topic, invoke `/content-ideator topic "<topic>"` (Mode D). It returns 5 specific filmable ideas inside the topic. Present them and ask Zach to pick 1+ idea to expand into angles.

### Stage 6 — Turn ideas into multiple angles
For each picked idea, invoke `/content-ideator angles "<idea>"` (Mode A). It generates 5 angle variations and WRITES 5 sibling rows to Airtable Content Pipeline as `Status=idea`. Confirm rows landed in Airtable before continuing. (Note: Mode A is the auto-write step — `/content-system` should announce "this writes N×5 rows to Airtable" before invoking, per `feedback_mode-a-auto-writes-5-rows.md`.)

### Stage 7 — Pick an angle
Two options:
- **Manual:** open Airtable, browse the `Status=idea` rows just written, pick one.
- **Skill-driven:** invoke `/content-builder` pipeline-pick (its default mode). It lists current `Status=idea` rows and prompts Zach to pick.

### Stage 8 — Build it into a filmable asset
Invoke `/content-builder` on the picked angle. It chains `ship-reference` → `ship-hooks` → `ship-card` → `ship-caption`, writes back to the Airtable row as `Status=scripting`, and saves the concept card to `content/scripts/<audience>-YYYY-MM-DD-<slug>.md`.

Output: filmable card + Airtable row updated. If the card has a comment-keyword CTA, verify the lead-magnet delivery gate from `governance/operating/lead-magnet-delivery.md` is satisfied (asset + delivery path defined).

### Stage 9 — PAUSE (manual)
Zach films + posts to TikTok / Reels. He then updates the Airtable row to `Status=posted` and pastes the post URL into the row.

This is the only stage `/content-system` does NOT execute. Wait for Zach to confirm posting before prompting Stage 10.

### Stage 10 — Feed performance back
Two cadences:

- **Per-post (24-48h after posting):** prompt Zach "Ready to ingest the video?" If yes, invoke `/analyze-content` for the posted Airtable row. It downloads the video, transcribes via Whisper, extracts hook + structure, writes to Supabase `my_content`.
- **Weekly:** prompt "Run weekly Performance Brief?" If yes, invoke `/shortform-analysis` to regenerate the Performance Brief from Supabase `my_content`. Also prompt to refresh Competitor Brief via `/competitor-analyst`.

Once Stage 10 runs, the loop closes and the next Stage 1 invocation (next session) has fresher signals to work from.

---

## Hard reference

`governance/operating/content-workflow.md` is the canonical source for phase definitions, status field values, and operating discipline. After Pass 1 the doc is at v1.4 with the operating principle as its top-level rule.

If a stage's behavior here ever conflicts with that doc, the doc wins — update this skill to match, never the other way around.

---

## Status field discipline

All Airtable Content Pipeline `Status` values are LOWERCASE: `idea`, `scripting`, `prep`, `filming`, `editing`, `posted`, `dead`. Per `internal/automations/content-system/airtable-ids.md` (verified live against the multipleSelects schema on 2026-05-16).

Never write `Idea`, `Scripted`, `Posted`, or `DEAD` — those don't exist in the Airtable schema, and a write with capitalized values will create a new option (drift) instead of using the canonical one.

---

## Skills NOT to call from /content-system

The operating principle: imported skills are reference material. Don't invoke them as primary content commands inside this orchestrator.

**Do not call from /content-system as a primary content command:**
- Any Noe Varner skill imported from `internal/automations/content-system/noe-downloads/` (reference only — their thinking is folded into Zach-native skills).
- Any Chase AI skill imported.
- Any Corey Haines marketing skill (`coreyhaines31/marketingskills`) — reference only when studying gaps.
- `compound-engineering:*`, `fullstack-dev-skills:*`, `sadd:*` packs — engineering utilities, not content.
- `superpowers:*` — useful for non-content work (brainstorming, debugging, writing-skills), legitimately. Just not as a primary content command inside this workflow.
- Retired Zach-native skills (in `_graveyard/` after Pass 1): `/ship-log`, `/content-scripter`, `/trend-scout`. They were retired explicitly. If their behavior is needed, the logic was migrated into `ship-hooks`, `ship-card`, or `/analyze-content` (see governance doc changelog v1.4 for migration map).
- `/hook-generator` directly — it's an internal reference tool called transitively by `ship-hooks` during `/content-builder`. Don't invoke from this orchestrator.

**Carousel exception:** `/carousel-system` and its four sub-skills (`/carousel-analysis`, `/carousel-ideator`, `/carousel-scripter`, `/carousel-creator`) are now Zach-native skills installed under `library/agent-skills/`. They are allowed primary commands for carousel work because they have been localized to the melibuilds.io content OS.

---

## Sub-skill ownership

The `ship-*` sub-skills are owned by `/content-builder`, not `/content-system`:
- `ship-reference` — pulls 3-5 recent high-performing TikToks for the topic
- `ship-hooks` — generates 3 hook triads (uses `hook-generator` internally)
- `ship-card` — produces the filmable shot list
- `ship-caption` — generates caption pack + hashtag sets
- `ship-trends` — trend-first content scouting

Never call `ship-*` directly from `/content-system`. Always route through `/content-builder` so the chain stays intact and Airtable writebacks happen at the right stage.

---

## Pass 1 / Pass 2 transitional note

This skill ships in Pass 1 (2026-05-16). Pass 2 will rename:
- `/content-pipeline` → `/content-ideation`
- `/analyze-content` → `/content-analysis`

The Mode A routing table above accepts BOTH the current name AND the future Pass 2 alias for those two skills (see the `(Pass 2 alias: ...)` notes in the table). When Pass 2 renames land, this skill keeps working without modification — the future names route correctly the moment they exist.

Pass 2 will also internalize the `ship-*` sub-skills under `/content-builder/references/`, removing them from top-level autocomplete. The ownership note above stays correct after that internalization — `/content-system` still routes to `/content-builder`, which now owns the helpers as internal docs.

---

## Output format

When Mode A routes to a sub-skill, present a brief routing receipt:

```
→ /content-system routed: "[user phrase]" → /<sub-skill>
   Invoking now...
```

Then invoke the sub-skill. Don't repeat sub-skill output verbatim — let it stream as the sub-skill formats it.

When Mode B walks the full chain, present a stage header before each stage:

```
=== STAGE [N] — [Stage name] ===
[Brief 1-sentence rationale for this stage]
```

Then invoke the stage's sub-skill. Wait for user confirmation between stages. Don't auto-chain without permission — the human is in the loop, and Stage 6 in particular writes to Airtable (announce the write before invoking).

---

## What this skill does NOT do

- Does not script videos directly (that's `/content-builder`)
- Does not generate ideas directly (that's `/content-pipeline` → `/content-ideator`)
- Does not analyze posts directly (that's `/analyze-content`)
- Does not invoke imported skill packs as primary content commands (operating principle)
- Does not modify Airtable schema or Supabase tables
- Does not film or post — Stage 9 is manual

---

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Routes to wrong sub-skill | Mode A intent table ambiguous for this phrase | Ask Zach one clarifying question before routing; don't guess |
| Mode B stalls at Stage 2 | Performance Brief missing, but skill didn't note pre-launch state | Surface "Pre-launch — no Performance Brief, skipping Stage 2" and proceed |
| Status value drift in Airtable | A sub-skill wrote capitalized `Idea` instead of lowercase `idea` | Audit the sub-skill's SKILL.md status references; fix to lowercase per the discipline section above |
| `/ship` invoked instead of `/content-builder` | Old habit / muscle memory | The Mode A table maps `/ship`, `/ship fitness`, `/ship melibuilds` as aliases to `/content-builder` — route through this orchestrator and the habit still works |
| Imported skill called as primary command | Operating principle violation — drift back to namespace clutter | Stop, route to the equivalent Zach-native skill. If the imported skill's thinking is genuinely useful but missing from Zach-native, log it for migration via `skill-creator:skill-creator` |

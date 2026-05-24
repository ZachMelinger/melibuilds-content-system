---
name: content-builder
description: "Phase 3 BUILD coordinator for melibuilds.io content workflow (see governance/operating/content-workflow.md v1.4+). Picks a Status=idea row from Airtable Content Pipeline and produces a filmable concept card by chaining ship-reference → ship-hooks → ship-card → ship-caption. Renamed from /ship on 2026-05-16 to better describe what it actually does. Default mode is pipeline-pick; explicit flags `/content-builder --build-first` and `/content-builder --trend-first` override. Post-video analysis is owned by /analyze-content (Phase 6), NOT by this skill. Trigger on: '/content-builder', '/content-builder fitness', '/content-builder melibuilds', 'build a script', 'concept card', 'build today's video', 'help me make a video', 'make me a tiktok', 'make me a reel', or 'let's ship' (old habit alias). Sub-coordinator of /content-system — /content-system routes here on 'make a video' intent."
---

# /content-builder — Phase 3 BUILD Coordinator

The Zach-native build skill. Phase 3 of `governance/operating/content-workflow.md`. Called by `/content-system` on "make a video" intent, or invoked directly. Owns audience detection, brand boundary, mode selection. Delegates the actual work to sub-skills:

| Sub-skill | What it owns | When invoked |
|---|---|---|
| `ship-reference` | Recent-FYP reference pull — 3-5 high-performing TikToks for the chosen topic, with verbatim hooks + visual moves + pacing | Always (Stage 4.5) |
| `ship-hooks` | 3 hook triads (spoken + on-screen text + visual, mixed strategies) — benchmarked against `ship-reference` and the latest Performance Brief when available | Always (Stage 5) |
| `ship-card` | Shot list / concept card (canonical 04-25 format) | Always (Stage 6) |
| `ship-caption` | Caption pack (3 variants) + hashtag pack | Always (Stage 7) |
| `ship-trends` | Trend-first scouting (YT + web searches against voice profile queries) | Only when `/ship --trend-first` is used |

Post-video analysis is **NOT** part of this chain — it's owned by `/analyze-content` (see Phase 6 of `governance/operating/content-workflow.md`). The retired `ship-log` skill is not invoked.

Each sub-skill is callable standalone. The coordinator is just for the full pipeline.

---

## Vault path

All file operations use `$MELIS_VAULT` from env. Equals `~/your-vault`. If not set, fall back to that absolute path and warn.

---

## Read first (every run)

1. `~/.claude/skills/_shared/voice-melibuilds.md` OR `voice-melifitness.md` (audience-matched)
2. `~/.claude/skills/_shared/zach-voice-signals.md` (Zach's real voice patterns)
3. `~/.claude/skills/_shared/creator-watchlist.md` (only if experiment mode)
4. `$MELIS_VAULT/content/post-log.md` (last 5-10 entries)
5. For melibuilds only: newest non-README markdown file in `$MELIS_VAULT/content/strategy/performance-briefs/` if one exists
6. For melibuilds only: newest non-README markdown file in `$MELIS_VAULT/content/strategy/competitor-briefs/` if one exists

If required files 1-4 are missing, STOP and report which one. If neither brief exists yet, continue and state "No briefs yet — using post log + FYP references only." If only the competitor brief exists (typical pre-launch state for melibuilds.io), say "No Performance Brief yet (no shipped posts); using competitor brief + FYP references."

---

## Stage 0 — Audience (HARD GATE)

Detect:
- `/content-builder` or anything mentioning AI / automation / n8n / Claude Code / agency / melibuilds → **melibuilds** (default)
- `/content-builder fitness` or anything fitness / running / lean / mindset → **fitness**
- Ambiguous → ASK in one line: *"melibuilds (agency) or fitness (@your-legacy-handle)?"*

Echo: *"Acting as Pragmatic Builder for melibuilds.io"* OR *"Working on @your-legacy-handle fitness content."*

**HARD brand boundary:** topic mismatches audience → STOP and flag. Brand bleed kills both brands.

---

## Stage 0.5 — Audience-target: Acquiring or Deepening (HARD GATE)

Ask:

> "**Acquiring** (this video is for strangers in the FYP — viewers who don't know you yet) or **deepening** (this is for your existing followers)?"

This is a real strategic distinction. The two modes pull the script in different directions:

| Target | What it changes |
|---|---|
| **Acquiring** (default below ~5k followers) | Hook addresses **the viewer**, not Zach. Skew "you"-heavy (~60%), problem-first, contrarian. Personal proof anchors a claim, then immediately turns back to the viewer. The video has to earn the stop without the viewer caring who Zach is yet. |
| **Deepening** (default above ~5k followers) | Story-first, "I"-heavy is fine. Existing followers care about Zach's life and personality — they'll stay for personal narrative. |

**Default for Zach right now: `acquiring`** (he's at <5k followers — strangers are the audience). Only override to `deepening` if the user explicitly wants a video for current followers.

The audience-target gets passed forward to `ship-reference` (filters which winners to surface) AND to `ship-hooks` (weights strategy and pronoun mix). Don't skip this stage — it's the single biggest reason scripts feel self-indulgent vs. magnetic.

---

## Stage 1 — Origin (default: Pipeline-Pick)

**Default behavior (no flag):** run Pipeline-pick. Read the existing `Status=idea` rows from Airtable Content Pipeline and have the user choose one.

Explicit flags override the default:
- `/content-builder --build-first` → Build-first mode
- `/content-builder --trend-first` → Trend-first mode (invokes `ship-trends`)

**(a) Build-first** (only when `--build-first` flag is set): ask *"What did you just build, break, or learn this week?"* Capture in 1-2 sentences. That's the topic. Skip to Stage 2.

**(b) Trend-first** (only when `--trend-first` flag is set): **invoke the `ship-trends` sub-skill.** Pass it the audience. It returns a Top 5 with sources. Present them. Wait for user pick. Pick becomes the topic.

**(c) Pipeline-pick (DEFAULT):** read the existing `Status=idea` rows from the Airtable Content Pipeline — the canonical pipeline state store. The base + table IDs live in `${MELIS_VAULT:-~/your-vault}/internal/automations/content-system/airtable-ids.md` (read it first if you don't already have them in context).

Use the Airtable MCP:

```
mcp__airtable__list_records({
  baseId: "YOUR_AIRTABLE_CONTENT_PIPELINE_BASE_ID",                              // from airtable-ids.md
  tableId: "YOUR_AIRTABLE_CONTENT_PIPELINE_TABLE_ID",                             // Content Pipeline
  filterByFormula: 'FIND("idea", ARRAYJOIN({Status})) > 0'  // Status is multipleSelects
})
```

Why the `FIND`/`ARRAYJOIN` formula: `Status` is a `multipleSelects` field per the live Airtable schema (verified 2026-05-16). A plain `{Status}="idea"` formula will NOT match — it compares against the array representation, not against any element. `FIND("idea", ARRAYJOIN({Status})) > 0` is the canonical membership check.

Present the returned rows to the user as a numbered list showing `Title (Topic)`. Wait for user pick. The picked row's `Title` becomes the slug seed, the `Topic` becomes the topic for the rest of the flow, and the row's `id` (format `recXXXXXXXXXXXXXX`) is what Stage 8b will use to write back. **Remember all three — Title, Topic, and record id.**

If the call returns `{records: []}` (no `Status=idea` rows in pipeline), tell the user *"Your pipeline has no `Status=idea` rows. Either invoke `/content-pipeline` to fill the inbox via Phase 1 ideation, or rerun with `--build-first` / `--trend-first` to source a topic outside the pipeline."*

**Do not use `internal/automations/content-system/scripts/pipeline_csv.py`.** That helper reads and writes a local CSV that is NOT the canonical pipeline state — Airtable is. The script survives only as archaeological reference and accepts only the legacy capitalized Status values (`Idea`, `Scripted`, etc.), which would also create drift against the live multipleSelects schema if invoked. Always go through the Airtable MCP.

---

## Stage 2 — Voice mode

Ask:

> "**Tight** voice (your default — strict to your signature) or **experiment** voice (try a hook structure or format that's working for top creators right now)?"

**Tight:** strict to `zach-voice-signals.md`.

**Experiment:** load `creator-watchlist.md` and follow its instructions — fresh web + YouTube searches for top-performing creators in the relevant space, extract 3 *moves* (hook structures, formats, visual moves), present them. User picks which to test.

For melibuilds (no shipped Reels yet), default to experiment unless user picks tight.

---

## Stage 3 — Length

Ask:

> "**Long** (30-60s, default — most of your videos) or **short** (≤30s, hot-take style)?"

Default long for fitness (real data: median ~50s). Default long for melibuilds.

---

## Stage 4 — Personal Angle (HARD — never skip, never assign)

Ask:

For **melibuilds**: *"What's the personal angle? What did YOU build, break, or learn here that an AI builder would relate to?"*

For **fitness**: *"What's your personal angle? What moment from your own life does this connect to?"*

If stuck, offer reframes (not angles):
- "What surprised you in the last 24-48h?"
- "What were you doing 2 hours ago vs. now? What's the feeling difference?"
- "What's the real reason you wanted to build / learn this?"

**Wait. Don't proceed until he answers.** Never invent his angle.

---

## Stage 4.5 — FYP Reference Pull

**Invoke the `ship-reference` sub-skill.** Pass it: audience, topic (1-2 sentences from Stage 1), audience-target (acquiring/deepening from Stage 0.5). It returns a brief with 3-5 recent high-performing TikToks for the topic — each with verbatim hook line, visual move, pacing — plus pattern observations and implications for hook generation.

Why this stage exists: voice profiles drift, the FYP doesn't. Generating hooks against a 18-day-old voice profile produces stale scripts. Pulling fresh references right before hook generation grounds the next stage in what's *actually* winning attention this week.

Show the brief to the user. They can:
- Approve the brief and continue (most common)
- Push back ("these aren't relevant — try different hashtags")
- Skip the references ("just generate hooks, skip the references this time")

If user skips, note that in the eventual concept card so post-mortem can flag whether unreferenced hooks underperform.

---

## Stage 4.6 — Brief Pull (melibuilds only)

For **melibuilds** runs, read **both** briefs if they exist. The Performance Brief is the primary signal (Zach's own data); the Competitor Brief is secondary context (what's working in the space).

### Performance Brief — primary

```bash
${MELIS_VAULT:-~/your-vault}/content/strategy/performance-briefs/
```

Read the newest `*.md` file except `README.md`. Extract only the `/ship` scripter brief and the concrete winning/losing patterns:

- best hook structures
- top-performing topics
- best visual formats
- outlier posts
- explicit "do more / stop / test next" guidance
- sample-size warning

If the brief says there are fewer than 20 analyzed personal posts, treat it as directional. Do not overfit. If no brief exists yet (typical pre-launch state for melibuilds.io), say so and continue.

### Competitor Brief — secondary

```bash
${MELIS_VAULT:-~/your-vault}/content/strategy/competitor-briefs/
```

Read the newest `*.md` file except `README.md`. Extract:

- Executive read (3-5 highest-leverage patterns to test)
- Hook framework gaps (frameworks competitors use that Zach hasn't tested)
- Topic gaps (high-performing topics competitors own)
- "Specific hooks to adapt" — for structural inspiration only, never copy wording

The Competitor Brief is **secondary** — never override the Performance Brief with competitor signals. When the Performance Brief is missing (pre-launch), the Competitor Brief becomes the primary directional signal.

If neither brief exists, proceed without them and say so.

For **fitness** runs, skip this stage unless the user explicitly asks to use the melibuilds analytics system for fitness, which should usually be rejected as brand bleed.

---

## Stage 5 — Hooks

**Invoke the `ship-hooks` sub-skill.** Pass it: audience, topic, personal angle, voice mode (tight/experiment), length, **audience-target (acquiring/deepening)**, **the ship-reference brief** (or "skipped" if user skipped Stage 4.5), **the Performance Brief excerpt** (or "none" if unavailable), and **the Competitor Brief excerpt** (or "none" if unavailable). It returns 3 hook triads (each = spoken + on-screen text + visual, mixed strategies) with Kallaway scores + recommendation, benchmarked against what's working in the FYP and, when available, Zach's own performance data plus competitor framework gaps.

For acquiring videos, ship-hooks should weight "you"-heavy direct-address strategies (problem-first, contrarian, question hooks) and target ~40/60 I-to-you ratio in spoken lines. For deepening, "I"-heavy story-first is fair game.

Wait for user to pick (or combine, or push back).

---

## Stage 6 — Shot List

**Invoke the `ship-card` sub-skill.** Pass it: audience, topic, angle, chosen hook, length, and (if Stage 1 origin was (c) Pipeline-pick) the pipeline `Title` so `ship-card` can write Hook/Script/Caption back to that row and flip `Status=scripting`. It returns the full shot list / concept card in canonical format.

---

## Stage 7 — Caption Pack

**Invoke the `ship-caption` sub-skill.** Pass it: audience, topic, slug, chosen hook. It returns 3 caption variants + 2 hashtag sets. Reads `post-log.md` to rotate hashtags.

---

## Stage 7.5 — Lead Magnet Delivery Gate

Read `$MELIS_VAULT/governance/operating/lead-magnet-delivery.md`.

If the chosen caption or CTA says `Comment KEYWORD`, do not treat the concept card as post-ready until these fields exist:

- **Lead keyword:** exact keyword, e.g. `SKILLS`
- **Lead magnet asset:** local asset path or external asset name
- **Lead magnet URL:** public/sendable link, or `manual draft only` if not ready yet
- **Delivery mode:** `Manual` or `Manychat`
- **Delivery status:** `Draft`, `Ready`, or `Live`

If the asset or URL is missing, save the card but mark it:

```markdown
**Post readiness:** NOT READY — lead magnet delivery missing.
```

If delivery is ready, include a `## LEAD MAGNET DELIVERY` section in the saved card.

---

## Stage 8 — Save

### 8a. Save the concept card

Save the combined output (shot list + caption pack) to:

```bash
${MELIS_VAULT:-~/your-vault}/content/scripts/[prefix]-[YYYY-MM-DD]-[slug].md
```

Prefix from voice profile:
- melibuilds → `melibuilds-YYYY-MM-DD-[slug].md`
- fitness → `melifitness-YYYY-MM-DD-[slug].md`

Slug: 3-6 lowercase hyphenated words. For Stage-1c (Pipeline-pick) origin, the slug should be `slugify(picked_Title)`; the slug is what `/analyze-content` will later use to match the Airtable row when ingesting performance data.

### 8b. Write back to Airtable Content Pipeline

Update the canonical state store (Airtable, base `YOUR_AIRTABLE_CONTENT_PIPELINE_BASE_ID`, table `YOUR_AIRTABLE_CONTENT_PIPELINE_TABLE_ID`). The exact MCP call depends on Stage 1 origin.

**For origin (c) Pipeline-pick** — the row already exists; update it by the record id captured in Stage 1c:

```
mcp__airtable__update_records({
  baseId: "YOUR_AIRTABLE_CONTENT_PIPELINE_BASE_ID",
  tableId: "YOUR_AIRTABLE_CONTENT_PIPELINE_TABLE_ID",
  records: [{
    id: "<recXXXX from Stage 1c>",
    fields: {
      Status: ["scripting"],                                  // multipleSelects → array
      Hook: "<spoken hook line>",
      "On-Screen Text Hook": "<text hook line>",              // optional if Stage 5 produced it
      Script: "content/scripts/<prefix>-<date>-<slug>.md",
      "Post Caption": "<caption variant 1>"
    }
  }]
})
```

**For origins (a) Build-first and (b) Trend-first** — no row exists yet; create it with the full field set in one call:

```
mcp__airtable__create_record({
  baseId: "YOUR_AIRTABLE_CONTENT_PIPELINE_BASE_ID",
  tableId: "YOUR_AIRTABLE_CONTENT_PIPELINE_TABLE_ID",
  fields: {
    Title: "<Card Title>",                                    // ≤60 char noun-phrase, Title Case
    Topic: "<topic 1-2 sentences>",
    Status: ["scripting"],                                    // skipping "idea" — card already exists
    Hook: "<spoken hook line>",
    "On-Screen Text Hook": "<text hook line>",
    Script: "content/scripts/<prefix>-<date>-<slug>.md",
    "Post Caption": "<caption variant 1>",
    Type: "Short",                                            // override to "Carousel" if applicable
    Mode: "TEST"                                              // or "REPEAT" / "REMIX" per origin
  }
})
```

Remember the new record's `id` — `/analyze-content` (Phase 6) needs it to link the posted video back to this row.

**Field discipline (don't drift):**
- `Status` is `multipleSelects` — MUST pass as an array (`["scripting"]`), never a bare string. Valid options are exactly `idea` / `scripting` / `prep` / `filming` / `editing` / `posted` / `dead` (all lowercase). Passing `"Scripted"` or `"Idea"` will silently create a new option in Airtable instead of selecting the canonical one — that's how the multipleSelects schema works, and it produces real drift.
- `Type` and `Mode` are `singleSelect` — pass as bare strings (`"Short"`, `"TEST"`).
- For origins (a) and (b), the derived `Title` is what `/analyze-content` will match against later via slugification when ingesting the posted video. Keep it tight and descriptive.

### 8c. Log the operation

Append ONE line to `$MELIS_VAULT/logs/operations.md`:
```
## [YYYY-MM-DD] content-builder | <audience> | <slug> — concept card + caption pack saved; pipeline row updated to Status=scripting
```

### 8d. Tell the user

> "Saved to `[path]`. Pipeline row `[Card Title]` set to `Status=scripting`. Hook to open with: '[spoken hook]'. Caption variant 1 is the recommended pairing. If the card has a comment-keyword CTA, finish the lead magnet delivery gate before posting. After you post, update the Airtable row to `Status=posted` with the post URL. 24-48h later, run `/analyze-content` to ingest performance data into Supabase."

---

## What `/content-builder` does NOT do

- Never assigns the personal angle
- Never writes word-for-word scripts (SAY lines are sayable but loose; he freestyles)
- Never crosses brand boundaries
- Never trusts voice signals as gospel — they're a baseline, not a ceiling
- Never bakes voice/pillars/banned phrases inline — all that lives in `_shared/`

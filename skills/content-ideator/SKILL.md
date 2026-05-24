---
name: content-ideator
description: "Phase 1 (IDEATE) of Zach's content workflow (governance/operating/content-workflow.md). Four modes — (D) `/content-ideator topic \"<topic>\"` takes a broad topic and surfaces 5 specific filmable ideas inside it [Phase 1b]. (A) `/content-ideator angles \"<idea>\"` takes ONE specific idea and generates 5 angle variations on it, written to Airtable as 5 sibling Status=idea rows [Phase 1c]. (B) `/content-ideator batch` produces 10 fresh ideas from Performance/Competitor briefs + research logs. (C) `/content-ideator weekly` runs Noe-style bucket-by-bucket BOF/MOF/TOF weekly planning. The full chain (research → topic → ideas → angles → Airtable) is coordinated by /content-pipeline. Bare `/content-ideator` with no args ASKS which mode. Only Mode A writes to Airtable; Modes D/B/C present in chat. Ideas only — never hooks (hooks are owned by /ship)."
---

# /content-ideator — Phase 1 (IDEATE) for melibuilds.io

Adapted from Noe Varner's NoeAI content-ideator for **melibuilds.io** (Zach's AI automation agency). Audience: consultants, agency operators, solopreneurs, Claude Code / AI builders. This skill owns Phase 1 of the content workflow — see `governance/operating/content-workflow.md`.

**Four modes:**
- **Mode D — Topic → Ideas (NEW, Phase 1b)** — Take ONE broad topic, surface 5 specific filmable ideas inside it with data backing. Chat-only output (no Airtable write); presents ideas for Zach to pick from. This is the "research a topic into shippable ideas" step.
- **Mode A — Idea → Angles (Phase 1c)** — Take ONE specific idea, generate 5 angle-distinct variations on it. Writes 5 sibling rows to Airtable Content Pipeline as Status=idea. The angles ARE the filmable units.
- **Mode B — Batch** — Generate 10 fresh ideas from Performance Brief + Competitor Brief + recent research logs. Writes 10 rows to Airtable.
- **Mode C — Weekly Plan** — Noe-style bucket-by-bucket BOF → MOF → TOF iterative loop. Writes locked ideas to Airtable. **Ideas only — never hooks.**

**Mode routing:**
- `/content-ideator topic "<topic>"` → **Mode D** (topic → 5 ideas, chat-only)
- `/content-ideator angles "<idea>"` OR `/content-ideator <seed sentence>` → **Mode A** (idea → 5 angles, writes Airtable)
- `/content-ideator batch` → **Mode B**
- `/content-ideator weekly` → **Mode C**
- Bare `/content-ideator` with no arguments → **ASK** which mode the user wants. Do not silently default.

**For the full Phase 1 chain (research → topic pick → Mode D → multi-idea pick → Mode A per idea → batch Airtable write), use `/content-pipeline` instead — it orchestrates this skill across all three Phase 1 sub-phases.**

---

## Vault path

`${MELIS_VAULT:-~/your-vault}`

## Audience gate (HARD)

Default: **melibuilds.io**. Detect from seed or ask one question:

> "melibuilds.io (agency) or fitness (@your-legacy-handle)?"

Never silently route to fitness for ambiguous prompts. **Mode C is melibuilds.io-only for now** — fitness has its own ideation flow via `/trend-scout`.

---

# Mode C — Weekly Plan (DEFAULT)

This is the active workflow when Zach says `/content-ideator`, "let's ideate," "give me reels," "fill the week," etc.

**Ideas only — never hooks. Hooks are Scripter's lane.**

The workflow is iterative bucket-by-bucket conversation, not a top-down brainstorm. Wide options inside each bucket, Zach picks/edits/adds, loop until bucket locked, then move to next.

---

## Phase 1 — Load Context (silent, parallel)

Read ALL of these before any ideation. Pull in parallel.

| Source | Purpose |
|---|---|
| Voice profile: `~/.claude/skills/_shared/voice-melibuilds.md` | Identity, pillars, banned phrases, audience |
| Vault CLAUDE.md: `${MELIS_VAULT}/CLAUDE.md` | Niche tiers (direct/adjacent/aspirational competitors), routing |
| Latest Performance Brief (if exists) → newest non-README `.md` in `${MELIS_VAULT}/content/strategy/performance-briefs/` | What's hitting, what's cooling, growth metrics |
| Latest Competitor Brief → newest non-README `.md` in `${MELIS_VAULT}/content/strategy/competitor-briefs/` | What's heating up across competitors |
| Latest research log → newest in `${MELIS_VAULT}/content/research-logs/` | What `/daily-content-researcher` surfaced recently |
| Airtable Content Pipeline `Ideas` view | Dedup — anything not Posted/DEAD is in flight |

**Airtable Details (read from `${MELIS_VAULT}/internal/automations/content-system/airtable-ids.md`):**
- Base: `${AIRTABLE_CONTENT_PIPELINE_BASE_ID}`
- Table: `${AIRTABLE_CONTENT_PIPELINE_TABLE_ID}` (Content Pipeline)
- Filter: `Status` is none of `Posted` or `DEAD`

If `airtable-ids.md` doesn't exist or its referenced base is unreachable, STOP and report the error. Do not fall back to a file-based inbox — `content/idea-bank.md` is retired (archived to `content/archive/idea-bank-pre-airtable.md` on 2026-05-15).

If Performance Brief doesn't exist yet (pre-launch state for melibuilds.io), note: "No Performance Brief yet — running on competitor + voice signals only."

---

## Phase 2 — Work Bucket by Bucket: BOF → MOF → TOF

**Critical:** Work ONE bucket at a time. Do NOT dump all buckets at once. Each bucket is fully locked before moving to the next.

### Inside each bucket — the iterative loop

```
1. Present format taxonomy
   - Show the universe of formats that exist for this funnel position
   - Each format gets: data backing + whether Zach has done it
   - Save to session file

2. Zach picks lanes / categories
   - Could be 1-3 categories per bucket
   - Could override the taxonomy entirely with his own direction

3. Surface ideas inside picked lanes
   - Concept + data backing ONLY
   - NEVER hooks (Scripter's job)
   - NEVER scripts (Scripter's job)
   - NEVER caption variations (Scripter's job)
   - Save to session file with checkbox per idea

4. Zach responds — could be any of:
   - "Lock #X" → mark ✅, update file
   - "Show more in category Y" → surface more options in that lane
   - "What about X?" → Zach added his own idea → lock it + add data backing
   - "Give me options for #X" → break one idea into angle variants
   - "Kill #X" → remove
   - "Reshuffle X to Y" → adjust

5. Loop back to step 4 until Zach says move on
```

Every Zach input = a turn. Every turn ends with the session file updated.

### Bucket-specific notes (adapted for melibuilds.io)

**BOF (Bottom of Funnel) — credibility/proof signals**

Categories:
- **Case study** — client win, methodology applied, before/after
- **Founder vlog** — what shipped this week, what broke, what's next
- **Build-in-public** — narrate the build of an automation/system in real time
- **System reveal** — step-by-step methodology, what's inside the agency's tooling
- **Milestone reveal** — first client, first $X month, first agent deployment
- **Failure post-mortem** — what didn't work and why
- **Retrospective** — quarter review, year review
- **Offer walkthrough** — what melibuilds.io builds, pricing model, scope
- **Strategic POV** — opinion on the AI agency landscape (Liam Ottley vs Nick Saraev vs Noe-style operators)

**MOF (Middle of Funnel) — value/proof/conviction, comment-keyword CTAs live here**

Categories:
- **Tactical tutorial** — Claude Code use case, n8n workflow, MCP server install
- **Workflow reveal** — "Here's the system I use for X"
- **Build-with-me** — film the actual build session
- **Demo** — show a finished tool/agent doing the work
- **A×B Tool Pairing** — combining 2 tools that aren't normally paired
- **Mini case study** — partial result, not the full client win
- **Listicle** — "5 ways to X with Claude Code"
- **Tier list** — agency tools, automation tools, AI agents
- **Versus** — "Cursor vs Claude Code", "n8n vs Zapier"
- **Contrarian POV** — "Everyone says X, here's what I'm doing instead"
- **News reaction** — Anthropic release, OpenAI announcement, Apify update
- **GitHub repo discovery** — surface a useful repo most haven't seen
- **Skill / prompt drop** — share a Claude Code skill or prompt that works
- **Hot take** — opinionated stance with payoff
- **Replace X** — "I replaced [SaaS/contractor/team member] with [agent/skill]"
- **Lead magnet** — gated value drop with comment-keyword CTA

**TOF (Top of Funnel) — broad reach plays, no CTAs (follow-for-more only)**

Categories:
- **Pattern-interrupt commentary** — visual or audio hook that stops the scroll
- **Hot take on AI agency space** — opinionated, designed for shares + comments
- **Accessible AI explainer** — for non-builders, no sales
- **AI-as-persona** — anthropomorphizing tools for relatable humor
- **Unexpected vertical pairing** — applying AI to non-tech industries (fitness coaching, law, plumbing)
- **Death pronouncement** — "X is dead" / "X is now obsolete"
- **Off-niche viral** — broad relatable AI/agency humor

### Default weekly slot allocation (Zach overrides freely)

- 7 reels (2 TOF / 4 MOF / 1 BOF)
- 3 carousels (2 MOF / 1 BOF)
- 0 YouTube (skip entirely for now)

---

## Phase 3 — Format Assignment (after all 3 buckets locked)

Only do this AFTER every bucket is fully locked across BOF + MOF + TOF.

1. Propose reel vs carousel per idea, with reasoning
2. Zach reshuffles ("make #2, #3, #4 carousels")
3. Update file with final formats

### Format-fit heuristics (not rules)

- Step-by-step tutorial → carousel (proven format for Claude Code walkthroughs)
- Visual hierarchy / layered breakdown → carousel ("7 LEVELS of X" type content)
- Numbered listicle / milestone → carousel
- Single-tool demo → reel
- Multi-tool stack demo → reel
- Meme / persona swap → reel
- Tier list → reel OR carousel (both work)

---

## Phase 4 — Save to Airtable

Use `mcp__airtable__create_record` for each locked idea.

**Airtable Details:**
- Base: `${AIRTABLE_CONTENT_PIPELINE_BASE_ID}` (from `airtable-ids.md`)
- Table: `${AIRTABLE_CONTENT_PIPELINE_TABLE_ID}`

**Per record (Noe's exact field structure):**

| Field | Value |
|---|---|
| `Title` | Self-explanatory title (reading title = knowing what the video is about). |
| `Status` | "idea" (lowercase — Zach's Airtable uses lowercase options) |
| `Type` | "Short" or "Carousel" |
| `Topic` | Bucket-tagged tag (e.g., "BOF Case Study", "MOF Tutorial", "TOF Hot Take") |
| `Materials & Research` | Topic description (see style below) |
| `Mode` | "REPEAT" (default) — switch to TEST for experimental new structures, REMIX if adapting a competitor framework |
| `Source Hook URL` | URL of the post inspiring the angle, if applicable (otherwise empty) |
| `Date Added` | Auto |

### Materials & Research style (HARD DISCIPLINE)

**Topic description + frame + CTA + data backing. That's it.**

NO prescriptive scripting language ("Slide-by-slide breakdown of...", "Method: he demoed...", "Self-positioning hook..."), NO decision-log ("why we picked this," "what was killed"). The Scripter needs to know **what the video is about + enough context to find what it needs.** Nothing more.

**Template:**
```
[1-2 line factual description of the video — who/what/when/numbers]

Frame: "[the angle / framing]"

CTA: [keyword → destination, + any caveat]

Data: [citations only — no interpretive language]
```

**Example (adapted for melibuilds.io):**
> Build-in-public video on automating Tuesday-morning DMs with Claude Code skill + n8n. Walks through the actual skill file, the n8n trigger, and a live demo of one DM getting drafted.
>
> Frame: "I gave up Tuesday mornings to a one-button system."
>
> CTA: comment "BUTTON" → DM with the skill file. Caveat: must have Claude Code installed.
>
> Data: Liam Ottley DM-automation reel 850K views 2026-04-30; Noe "replaced marketing team" reach pattern; melibuilds.io voice profile "Tuesday morning used to be 90 min — now it's 10".

Use `typecast: true` for singleSelect fields (Status, Type, Topic, Mode).

After saving, confirm in chat:
```
All [N] saved to Airtable Content Pipeline. Status="idea" — /content-scripter picks up next.

| Record ID | Title | Type | Bucket |
| recXXXXXX | [Title] | [Short/Carousel] | [BOF/MOF/TOF] |
...
```

---

## File Discipline (Mode C)

Every session writes to:

```
${MELIS_VAULT}/content/idea-sessions/ideation-{YYYY-MM-DD}.md
```

**File structure:**
```markdown
# Ideation Session — Week of {date}

**Status:** [Phase X — current bucket]
**Mode:** Step-by-step, idea-first.

**Inputs loaded:** [list 5 sources]

# FORMAT ASSIGNMENT (filled after all buckets locked)
[table — idea + format]

# STEP 1 — BOF
## Format taxonomy
[table]
## Locked ideas
- [x] **B1.** ✅ LOCKED — [title]. Data: [...]
## Killed / passed
- [ ] [title] — [why killed]

# STEP 2 — MOF
[same structure]

# STEP 3 — TOF
[same structure]
```

**Update file EVERY turn.** No batching. Chat = pointer to file + locked items + confirmations only.

---

## Mode C Hard Rules

1. **Ideas only — never hooks.** Hooks/scripts/captions = Scripter. Don't even tier-list hook angles during refinement.
2. **All ideas data-backed.** Cite Performance Brief, Competitor Brief, research log, voice profile, or Zach's own pipeline winners. No unsupported picks.
3. **Bucket by bucket.** Never dump multiple buckets at once. Lock one, move on.
4. **Wide → narrow within each bucket.** Present many options, lock few. Backups noted in file but not saved to Airtable.
5. **File-first, chat-terse.** Full brainstorm goes to disk. Chat = pointer + locks + confirmations.
6. **Skip YouTube entirely.** Type field is always "Short" or "Carousel."
7. **Format = Phase 3, after all ideas locked.** Don't assign format at brainstorm time.
8. **Dedup mechanically.** Anything in active Airtable pipeline (not Posted/DEAD) is auto-killed. Surface kills at the top.
9. **Voice consistency.** Each idea must fit the 4 pillars from voice-melibuilds.md. Audience is non-enterprise.
10. **Brand boundary.** melibuilds.io ideas never bleed into fitness territory. Hard stop.

---

# Mode D — Topic → Ideas (Phase 1b)

User invokes:
- `/content-ideator topic "<topic>"`
- "give me ideas inside [topic]"
- Called by `/content-pipeline` as the second step after research returns a picked topic

**Phase 1b** of the content workflow — bridges Phase 1a (research surfaces topics) and Phase 1c (angles get generated per picked idea).

## Process

1. **Load context (parallel reads):**
   - Voice profile: `~/.claude/skills/_shared/voice-melibuilds.md`
   - Latest Performance Brief (if exists): newest non-README `.md` in `${MELIS_VAULT}/content/strategy/performance-briefs/`
   - Latest Competitor Brief: newest non-README `.md` in `${MELIS_VAULT}/content/strategy/competitor-briefs/`
   - Latest research log: newest in `${MELIS_VAULT}/content/research-logs/`

2. **Generate 5 specific filmable ideas inside the topic.** Each idea must be:
   - A 1-2 sentence specific concept (NOT another topic — a thing Zach could actually film a single video about)
   - Data-backed: cite which brief / research log / voice signal supports it
   - Distinct from the other 4 (no near-duplicates)
   - Within melibuilds.io voice + audience (no fitness bleed)

3. **Present in chat — do NOT write to Airtable.** Airtable writes happen downstream in Mode A after angles are generated.

## Output format

```
Topic: <input topic>
Audience: melibuilds.io
Briefs consulted: <Performance | Competitor | none>

---

### Idea 1 — <short noun-phrase title>
**Concept:** <1-2 sentence specific filmable concept>
**Data backing:** <citation: which brief / research log / voice signal>
**Format hint:** <short reel | carousel | both work>

### Idea 2 — ...
...
### Idea 5 — ...

---

**Pick which ideas you want angles for** (one, several, or all 5). Each picked idea will get 5 angle variations written to Airtable via Mode A.
```

## After Zach picks

For each picked idea, invoke Mode A on it. Mode A writes 5 sibling Airtable rows per idea. So picking 3 ideas → 15 angles in Airtable in one session.

If the user is running `/content-pipeline`, the coordinator handles the multi-idea fan-out automatically — Mode D just returns the 5 ideas and waits for the coordinator's signal.

---

# Mode A — Idea → Angles (Phase 1c)

User invokes:
- `/content-ideator <seed idea sentence>`
- "/content-ideator give me 5 variations of <topic>"
- `/content-ideator angles "<idea>"`

Take the seed. Generate **5 variations** that are all the same TOPIC but different angles. Variation strategies (pick 5 across these — don't repeat angles):

| # | Angle | Pattern |
|---|---|---|
| 1 | The build-in-public | "I just built X. Here's what broke." |
| 2 | The contrarian take | "Everyone says X. Here's what I'm doing instead." |
| 3 | The mistake post-mortem | "I wasted 3 weeks on X. Don't do this." |
| 4 | The asymmetric tutorial | "The 90-second version of X most tutorials skip." |
| 5 | The leverage flex | "How I do X in 10 min that used to take 4 hours." |
| 6 | The behind-the-scenes | "What it actually looks like to ship X (raw)." |
| 7 | The persona reframe | "X explained for someone who's never coded before." |
| 8 | The data flex | "<specific number> from the last week of doing X." |

For each of the 5 chosen:
- **Hook line** (≤ 12 words, spoken)
- **On-screen text** (≤ 6 words, hook-aligned)
- **Format** — face-cam / screen-rec / split-screen / static-overlay / b-roll-narration
- **Angle name** (one of the 8 above)
- **Why it has potential** — one sentence grounded in the voice profile + Performance Brief if available

### Output format (Mode A)

```
Mode: Multiply
Audience: melibuilds.io
Seed: <seed idea>

---

### Variation 1 — <angle name>
**Hook:** <≤12 words, spoken>
**On-screen:** <≤6 words>
**Format:** <face-cam | screen-rec | split-screen | static-overlay | b-roll-narration>
**Why:** <one sentence>

### Variation 2 — <angle name>
...

### Variation 5 — <angle name>
...

---

**Recommended winner:** Variation <N> — <one-sentence reason>
**Pair-shot opportunity:** <two variations that could be filmed on the same day to save setup time>
```

### After generation — Mode A writes ALL 5 to Airtable

Mode A writes all 5 variations to Airtable Content Pipeline as 5 sibling rows — no manual pick step before save. Zach can then prune from inside Airtable (or set unwanted ones to `Status=dead`).

Use `mcp__airtable__create_record` once per variation. Base + table IDs from `${MELIS_VAULT}/internal/automations/content-system/airtable-ids.md`. Per row:

| Field | Value |
|---|---|
| `Title` | The variation's hook line, shortened to a Title Case noun-phrase ≤60 chars |
| `Status` | "idea" (lowercase) |
| `Type` | "Short" (default for Mode A) |
| `Topic` | The shared seed topic — same value across all 5 sibling rows. This is what links them. |
| `Materials & Research` | The Mode A entry — Hook + On-screen + Format + Why (one block) |
| `Mode` | "REPEAT" |
| `Source Hook URL` | empty unless seed came from a specific competitor post |

The shared `Topic` value is what makes the 5 rows queryable as a sibling group. Future `/ship` calls picking one of the 5 can find the others via the `Topic` field.

After saving, confirm in chat:
```
5 angles for "<seed topic>" saved to Airtable Content Pipeline. All Status=idea. /ship is the next step — it picks one and builds the concept card.

| Record ID | Title | Angle |
| recXXXXXX | [Title] | [angle name] |
...
```

**Note:** `content/idea-bank.md` is RETIRED. Do not write to it.

---

# Mode B — Batch (Legacy)

User invokes:
- `/content-ideator batch`

Generate **10 fresh ideas** by pulling from:

1. **Performance Brief winners** — Zach's top-performing topics. Take the top 3 and generate 1 new idea per.
2. **Competitor Brief gaps** — frameworks competitors use that Zach hasn't. Take top 3 and adapt 1 new idea per.
3. **Recent trends** — newest research log in `content/research-logs/`. Surface 2 trending angles.
4. **Stale Airtable ideas** — query Airtable Content Pipeline for `Status=idea` rows older than 14 days that haven't been filmed, and refresh 2 with current angles (new framing pulled from latest Performance/Competitor brief).

Each idea gets the same structure as Mode A (hook + on-screen + format + angle + why).

---

## What this skill does NOT do

- Does not write full scripts. That's `/content-scripter`.
- Does not generate hooks alone in Mode C. That's `/ship-hooks` or `/content-scripter` Step 1.
- Does not auto-film, auto-schedule, or auto-post. Pure ideation.
- Does not cross brand boundaries. Audience is a hard gate.

---

## Part of the melibuilds.io Content System

See `governance/operating/content-workflow.md` for the canonical 5-phase flow. This skill owns Phase 1.

```
PHASE 1 IDEATE:    /content-ideator (this skill) — Modes A/B/C → Airtable Status=idea
                   /daily-content-researcher — daily trend scan → Airtable Status=idea
PHASE 2 PRIORITIZE: open Airtable OR /ship reads pipeline
PHASE 3 BUILD:     /content-builder → ship-reference → ship-hooks → ship-card → ship-caption → Airtable Status=scripting
PHASE 4 FILM/POST: manual; update Airtable Status=posted
PHASE 5 ANALYZE:   /analyze-content (per video) → Supabase
                   /shortform-analysis (weekly) → Performance Brief
                   /competitor-analyst (weekly) → Competitor Brief
```

**Retired (do not invoke for content work):** `/content-scripter`, `/ship-log`, `/hook-generator` (direct), `/trend-scout` (alias of `/daily-content-researcher`), `content/idea-bank.md` (archived).

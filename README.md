# melibuilds.io content system — skills bundle v1

These are the 7 Claude Code skills that run my content workflow end-to-end. One skill (`/content-system`) is the front door. It either routes one of my natural-language prompts ("make a video", "fill my pipeline", "analyze my last post") to the right phase coordinator, or it walks the full 10-stage loop in order.

Today I ran it, told it nothing, and it picked which video to film by reading live GitHub Trending data + my competitor brief. The video you're watching IS the proof — the system picked itself as the topic.

This bundle ships the actual SKILL.md files. Not a sanitized public template. The personal IDs (Airtable base, Supabase project, my handle, follower count) are replaced with `YOUR_*` placeholders. Everything else — the vault structure, the workflow logic, the prompts, the SQL queries, the field discipline rules — is exactly how it runs on my machine.

**Use this as a study + adapt kit, not a turnkey install.** The skills are heavily coupled to my vault layout. You'll need to either match that layout or rewrite the path references. The README's Setup section tells you what.

---

## The 7 skills

| # | Skill | What it does |
|---|---|---|
| 1 | `/content-system` | **Front door.** Routes intent to a phase coordinator, or walks the full 10-stage Noe-style loop end-to-end. |
| 2 | `/content-pipeline` | **Phase 1 IDEATE.** Chains research → topic pick → topic-to-ideas → multi-idea pick → idea-to-angles → batch Airtable write. One invocation stockpiles a week of filmable angles. |
| 3 | `/content-ideator` | **Idea generation.** Four modes. Mode D: topic → 5 specific ideas. Mode A: idea → 5 angle variations (writes to Airtable). Mode B: batch from briefs. Mode C: weekly BOF/MOF/TOF planning. |
| 4 | `/daily-content-researcher` | **Phase 1a RESEARCH.** Live-scrapes X, Reddit, GitHub Trending, and news via Apify. Reads + evaluates every result against my content pillars. Writes a research log + Top 10 to the vault. |
| 5 | `/content-builder` | **Phase 3 BUILD.** Picks a `Status=idea` row from Airtable, then chains `ship-reference` → `ship-hooks` → `ship-card` → `ship-caption` to produce a filmable concept card. |
| 6 | `/analyze-content` | **Phase 6 per-post analysis.** Downloads a posted video, transcribes via Whisper, extracts hooks via Claude/GPT, runs Gemini visual analysis, writes to Supabase + Airtable. |
| 7 | `/competitor-analyst` | **Phase 6 competitor intelligence.** Reads `my_content` + `competitor_content` from Supabase, writes a head-to-head brief showing which hooks/topics/formats competitors win with that I haven't tested. |

---

## How they chain

```
   ┌──────────────────── /content-system ────────────────────┐
   │  Front door. Routes intent, or walks the full loop.     │
   └────┬──────────────┬──────────────┬──────────────┬───────┘
        │              │              │              │
        ▼              ▼              ▼              ▼
   Phase 1        Phase 3        Phase 6        Phase 6
   IDEATE         BUILD          ANALYZE        ANALYZE
   ──────────     ──────────     ──────────     ──────────
   /content-      /content-      /analyze-      /competitor-
   pipeline       builder        content        analyst
        │              │              │              │
        ▼              ▼              ▼              ▼
   /daily-        ship-          (per-post,     (head-to-head
   content-       reference      Whisper +      vs Supabase
   researcher     ship-hooks     Gemini, →      competitor data,
        │         ship-card      Supabase)      → brief)
        ▼         ship-caption
   /content-                     The `ship-*` helpers are owned by
   ideator                       /content-builder, not exposed top-level.
```

The thing that makes this work is that every phase reads + writes to the same canonical state stores:

- **Airtable Content Pipeline** — every row is a single video idea. `Status` field tracks where it is in the loop: `idea → scripting → prep → filming → editing → posted → dead` (all lowercase, multipleSelects field).
- **Supabase** — `my_content` (every analyzed post) + `competitor_content` (every analyzed competitor post). Source of truth for performance analysis + competitor briefs.
- **Vault filesystem** — voice profile, performance briefs, competitor briefs, research logs, concept cards, post log. All markdown.

If those three stores don't exist on your machine, the skills will work in degraded mode (they note what's missing and skip stages) but won't be useful long-term until you build them.

---

## Install

Drop each skill directory into your local `~/.claude/skills/` folder:

```
~/.claude/skills/
├── content-system/SKILL.md
├── content-pipeline/SKILL.md
├── content-ideator/SKILL.md
├── daily-content-researcher/SKILL.md
├── content-builder/SKILL.md
├── analyze-content/SKILL.md
└── competitor-analyst/SKILL.md
```

Claude Code auto-discovers skills on next session start. Invoke any of them with `/<skill-name>` (e.g. `/content-system`).

---

## Setup (what you need to provide)

These skills reference your personal infra. Fill these in or the skills will halt at the relevant step:

### 1. Airtable Content Pipeline base

Create an Airtable base with a `Content Pipeline` table. Required fields:

| Field | Type | Options / Notes |
|---|---|---|
| `Title` | Single-line text | The video's working title |
| `Topic` | Single-line text | Broader topic this video sits under |
| `Status` | **MultipleSelects** | Options (lowercase): `idea`, `scripting`, `prep`, `filming`, `editing`, `posted`, `dead` |
| `Type` | SingleSelect | `Short`, `Carousel` |
| `Mode` | SingleSelect | `TEST`, `REPEAT`, `REMIX` |
| `Hook` | Long text | Spoken hook line |
| `On-Screen Text Hook` | Long text | Persistent text overlay |
| `Script` | Long text | Path or URL to the concept card |
| `Post Caption` | Long text | The post's caption |
| `Materials & Research` | Long text | Research notes, sources, framing |
| `Source Hook URL` | URL | Optional — origin post if remixing |
| `Date Added` | Created time | Auto |

Replace `YOUR_AIRTABLE_CONTENT_PIPELINE_BASE_ID` and `YOUR_AIRTABLE_CONTENT_PIPELINE_TABLE_ID` in the SKILL.md files with your base + table IDs. The skills assume you have the Airtable MCP installed and authed.

### 2. Supabase project

Two tables: `my_content` (your posts) and `competitor_content` (their posts). Column schema is documented inline in `analyze-content/SKILL.md` under "Schema Contract Check."

Replace `YOUR_SUPABASE_PROJECT_REF` in the SKILL.md files with your Supabase project ref. The skills assume you have the Supabase MCP installed.

### 3. Voice profile

Several skills read `~/.claude/skills/_shared/voice-<your-brand>.md` for identity, pillars, banned phrases, audience definition, and hook rules. The skills won't work without this file existing. Create one for your brand — mine is a few hundred lines and gets read at runtime by every content skill.

Minimum sections:

- Identity (brand name, founder name, what you do)
- Persona (the voice you write in)
- Pillars (your 3-5 content categories)
- Audience (who the content is for / not for)
- Voice rules (banned phrases, do/don't examples, language constraints)
- Hard rules (specific structural rules you've learned matter — mine include "no question hooks", "no the word 'free'", "no secret-reveal openers", "3rd-grade language target")

### 4. The four operational docs (optional but recommended)

The skills look for these vault files. If missing, they fall back gracefully:

- `governance/operating/content-workflow.md` — canonical phase definitions for your loop
- `governance/operating/lead-magnet-delivery.md` — your DM delivery process for comment-keyword CTAs
- `content/strategy/performance-briefs/*.md` — auto-generated by `/shortform-analysis` (a skill not in this bundle — feed it from Supabase yourself)
- `content/strategy/competitor-briefs/*.md` — auto-generated by `/competitor-analyst`

### 5. The `ship-*` sub-skills (not in v1)

`/content-builder` chains four sub-skills (`ship-reference`, `ship-hooks`, `ship-card`, `ship-caption`) that aren't included in this v1 bundle. They're tightly coupled to my voice profile + Kallaway hook database. Until v2 ships them, `/content-builder` will halt when it tries to invoke them.

If you want to study the full chain in v1, read `content-builder/SKILL.md` — it documents the contract for each sub-skill (what gets passed in, what comes back) so you can write your own equivalents.

### 6. The `analyze-content` Python scripts (not in v1)

`/analyze-content` references local Python scripts at `~/.claude/skills/analyze-content/scripts/batch_analyze.py` for bulk video processing. ~1700 lines of code with their own API key plumbing. Not in v1. The skill works without them via per-video sub-agents (slower but identical output).

---

## What's missing from v1 (planned for v2)

- The `ship-*` sub-skills that `/content-builder` chains
- The `/shortform-analysis` skill that writes the weekly Performance Brief
- The Python batch scripts under `analyze-content/scripts/`
- The `/scrape-competitors` skill that feeds `competitor_content` in Supabase
- The hook database (Kallaway 404 + Noe 86 rows) that `ship-hooks` queries

Comment SYSTEM on a future post if you want v2 when it ships.

---

## Attribution

The workflow is adapted from [Noe Varner's NoeAI content system](https://noevarner.com). I learned the bucket-by-bucket BOF/MOF/TOF discipline, the agentic-evaluation researcher pattern, and the Mode A/D split from him. The 7 skills here are my rewrites against my own voice + audience, but the structural debt is real.

Hook frameworks reference [Brendan Kallaway's hook database](https://kallaway.com) (404 proven hooks) and Noe's top-87 hook database.

---

## License

MIT. Fork it, gut it, rebrand it, ship it. Two asks if you do use this:

1. Don't sell it as your own course / product. Adapting the system for your own content is encouraged; reselling the skill files is not.
2. If you ship something good with it, tell me — I'll boost it on melibuilds.io.

— Zach Melinger, melibuilds.io

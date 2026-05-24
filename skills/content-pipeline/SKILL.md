---
name: content-pipeline
description: "Full Phase 1 IDEATE chain for melibuilds.io content — research → topic pick → topic-to-ideas → multi-idea pick → idea-to-angles → batch Airtable write. One invocation runs the whole funnel and stockpiles a week's worth of filmable angles in Airtable as Status=idea rows. Use this skill whenever Zach says 'let's ideate', 'fill the pipeline', 'find me content ideas', 'run the ideation chain', '/content-pipeline', or any 'I want a batch of content ideas to stockpile, starting from research not from my head' ask. Chains: /daily-content-researcher → /content-ideator topic → /content-ideator angles. Per governance/operating/content-workflow.md Phase 1."
---

# /content-pipeline — Phase 1 IDEATE Coordinator

Single entry point for Zach's full ideation chain. Research → Topic → Ideas → Angles → Airtable. Built so Zach never faces a blank page: research drives every choice, and one session produces a week of filmable angles.

This skill **coordinates** existing sub-skills — it does not duplicate their work. It owns the flow + the multi-pick logic + the batch Airtable write summary.

---

## Vault path

`${MELIS_VAULT:-~/your-vault}`

---

## Stage 0 — Audience (HARD GATE)

Default: **melibuilds.io**.

If the user explicitly says fitness / @your-legacy-handle / runs `/content-pipeline fitness`, route to fitness audience. Otherwise melibuilds.

Echo: *"Running the IDEATE chain for melibuilds.io."*

---

## Stage 1 — Phase 1a: Research

Goal: surface Top 10 topics worth filming, with data backing.

**Default path:** invoke `/daily-content-researcher melibuilds` (or `/daily-content-researcher fitness` for fitness runs). Wait for it to return Top 10 topics with scores + data citations.

**Fast path:** if a fresh research log exists at `${MELIS_VAULT}/content/research-logs/` (today's date or yesterday's), offer to reuse it instead of re-scraping. Ask:

> "Fresh research from [date] exists with [N] topics. Reuse, or run a fresh scan? (reuse / fresh)"

If reuse, parse the log and present its top 10. If fresh, invoke `/daily-content-researcher`.

**Edge case:** if `/daily-content-researcher` returns 0 topics or fails, fall back to:
1. Read latest Competitor Brief from `${MELIS_VAULT}/content/strategy/competitor-briefs/`
2. Surface 5-10 topics derived from competitor "Topic gaps" and "Hook framework gaps" sections
3. Flag in chat: "Research scrape failed; using Competitor Brief as topic source."

---

## Stage 2 — Topic pick

Present the Top 10 topics as a numbered list. Each entry shows:
- The topic (1 line)
- Why it scored (1 line, citation)
- A heat indicator if available (score / virality flag)

Ask:

> "Which topic do you want to ideate inside? (pick 1)"

Wait for Zach to pick. Don't pick for him. If he says "I'll pick #3 and #7", clarify: this stage is one topic at a time. Run the chain on one topic this session; he can re-run for the second topic next session. (Avoid scope explosion in one ideation run.)

---

## Stage 3 — Phase 1b: Topic → Ideas

**Invoke `/content-ideator topic "<picked topic>"`** — see content-ideator SKILL.md Mode D. It returns 5 specific filmable ideas with data backing.

Present the 5 ideas to Zach. Do NOT write to Airtable yet.

---

## Stage 4 — Multi-idea pick

Ask:

> "Which ideas do you want angles for? Pick one, several, or all 5. (e.g., '1, 3, 4' or 'all')"

Wait for Zach's pick. Parse the list of picked idea numbers. Validate: at least 1 picked, at most 5.

**Confirm the cost** in one line before proceeding:

> "Picked [N] ideas → that's [N × 5] = [N*5] angles to write to Airtable. Proceed?"

Wait for yes/go-ahead. (One-line confirmation, not a multi-step ask — keep momentum.)

---

## Stage 5 — Phase 1c: Idea → Angles (per picked idea)

For each picked idea (in order):

1. **Invoke `/content-ideator angles "<idea concept>"`** — see content-ideator SKILL.md Mode A. It generates 5 angle variations.
2. **Mode A writes 5 sibling Airtable rows** to the Content Pipeline base (`YOUR_AIRTABLE_CONTENT_PIPELINE_BASE_ID` / `YOUR_AIRTABLE_CONTENT_PIPELINE_TABLE_ID`). Each row:
   - Status: `idea`
   - Type: `Short`
   - Topic: the **research topic** from Stage 2 (shared across ALL rows in this session, regardless of which sub-idea they came from — this enables future grouping)
   - Materials & Research: `Idea: <parent idea concept>` + the angle block (Hook + On-screen + Format + Why)
   - Title: the angle's hook line, Title Case, ≤60 chars
   - Mode: `REPEAT`

3. **Report progress in chat** between ideas: "✅ Idea 1 done — 5 angles saved. Moving to idea 2..."

If Mode A fails on any single idea (Airtable error, voice violation, etc.), stop the chain, report the failure, and ask Zach how to proceed (retry / skip / abort).

---

## Stage 6 — Summary + handoff to BUILD

After all picked ideas processed, surface a single summary block:

```
✅ IDEATE chain complete.

Topic: <research topic>
Ideas processed: <N>
Angles saved to Airtable: <N × 5>

All rows: Status=idea, Topic="<research topic>".

You now have <N × 5> filmable angles in the Airtable Content Pipeline.

Next step: run /ship — it'll let you pick one of these angles and build today's concept card.
```

Also log one line to `${MELIS_VAULT}/logs/operations.md`:

```
## [YYYY-MM-DD] content-pipeline | melibuilds | topic="<topic>" | <N> ideas → <N*5> angles saved
```

---

## What `/content-pipeline` does NOT do

- Never picks topics or ideas for Zach — every pick is his.
- Never writes hooks (hooks are owned by `/ship` later).
- Never writes scripts (also `/ship`).
- Never crosses brand boundaries — audience gate at Stage 0 is hard.
- Never auto-films or auto-posts.
- Never bypasses the existing skill chain — it composes `/daily-content-researcher` + `/content-ideator` Modes D and A; it doesn't duplicate their logic.

---

## Failure modes + handling

| Symptom | Cause | Fix |
|---|---|---|
| `/daily-content-researcher` returns no results | Apify rate limit / search returned empty | Fall back to Competitor Brief topics (Stage 1 edge case) |
| `airtable-ids.md` missing | NoeAI install incomplete | STOP and tell Zach to re-run NoeAI Phase C1 |
| Airtable create_record errors | Auth / schema mismatch | Stop the chain, report the specific row that failed, save the angle to chat so it's not lost |
| Zach picks 0 ideas in Stage 4 | Nothing resonated | Offer: regenerate Mode D with different angle weighting, OR pick a different topic from Stage 2's list |
| Zach wants to picks > 5 ideas | Out of bounds | Cap at 5; Mode D only produces 5 — if he wants more, re-run on a new topic |

---

## Where this fits

`/content-pipeline` is Phase 1 of the canonical content workflow — see `governance/operating/content-workflow.md`.

```
Phase 1 IDEATE     ← /content-pipeline (THIS SKILL)
Phase 2 PRIORITIZE ← manual Airtable browse OR /ship pipeline-pick
Phase 3 BUILD      ← /ship
Phase 4 FILM/POST  ← manual
Phase 5 ANALYZE    ← /analyze-content, /shortform-analysis, /competitor-analyst
```

Run me when Zach wants to fill the inbox. Run `/ship` when he wants to film. Run `/analyze-content` after a video posts.

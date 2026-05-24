---
name: competitor-analyst
description: Generate a competitor brief from Supabase personal and competitor content data — head-to-head comparison surfacing hooks, topics, formats, and outliers competitors crush that the user hasn't tested. Use for '/competitor-analyst' or monthly competitor intelligence. Adapted from Noe Varner's NoeAI Content System Lesson 2.4, localized to melibuilds.io.
---

# /competitor-analyst — Head-to-Head Competitor Brief

Reads analyzed content from Supabase simple mode (`my_content` + `competitor_content`), compares them, and writes a structured brief that says exactly what hooks/topics/formats competitors are winning with that the user hasn't tested. Designed to feed `/ship-hooks` as a *secondary* signal — the user's own Performance Brief always takes priority.

---

## Vault path

All file operations use `${MELIS_VAULT:-~/your-vault}`. Output goes to `$MELIS_VAULT/content/strategy/competitor-briefs/`.

---

## Preconditions (verify before doing anything)

Run these checks. If any fails, STOP and tell the user which precondition isn't met.

1. **Supabase simple mode is live.** Required tables: `my_content`, `competitor_content`.
2. **Personal content rows exist.** Query: `SELECT count(*) FROM public.my_content WHERE analyzed_at IS NOT NULL;` If less than 5, surface *"Only N personal rows analyzed — brief will be directional. Run /analyze-content first for a more rigorous read."*
3. **Competitor content rows exist.** Query: `SELECT account_handle, count(*) FROM public.competitor_content GROUP BY account_handle;` Require >=1 competitor with >=5 rows. If empty, STOP and tell the user to run `/scrape-competitors` first.
4. **Output dir exists.** `mkdir -p "$MELIS_VAULT/content/strategy/competitor-briefs"`.

The user's handles come from `internal/automations/content-system/credentials.env` (`META_IG_USER_ID` resolves to `your-legacy-handle` or `melibuilds_io` — never hardcode `noevarner`).

---

## Input

Optional arguments:
- **`--audience [melibuilds|fitness]`** — restricts the brief to one audience's competitors when the roster is available. Default: melibuilds unless Zach explicitly says fitness.
- **`--since YYYY-MM-DD`** — only consider competitor posts on/after this date. Default: 90 days ago.
- **`--top-n N`** — how many competitor hooks/topics to surface per section. Default: 5.

---

## Step 1 — Load the latest user Performance Brief (if available)

Read the newest `content/strategy/performance-briefs/*.md` (excluding `README.md`). Extract the user's top-performing hook structures + topics + visual formats. This becomes the **comparison baseline** — what works for the user vs. what works for competitors.

If no brief exists, proceed without it but note in the output's data-quality section: *"No Performance Brief available — comparison is competitor-only, not head-to-head."*

---

## Step 2 — Pull competitor stats from Supabase

Run these queries via Supabase SQL. Use `competitor_content` first; use `my_content` only for gap checks.

**Competitor overview:**
```sql
SELECT
  account_handle,
  count(*) as posts,
  round(avg(views)::numeric, 0) as avg_views,
  round(avg(outlier_score)::numeric, 2) as avg_outlier,
  sum((performance_bucket = 'breakout')::int) as breakouts
FROM public.competitor_content
WHERE posted_at >= '<since>'
GROUP BY account_handle
ORDER BY breakouts DESC NULLS LAST, avg_views DESC;
```

**Top competitor hooks (one row per competitor, breakouts only):**
```sql
SELECT
  account_handle, spoken_hook, hook_structure, topic, views, outlier_score
FROM public.competitor_content
WHERE posted_at >= '<since>'
ORDER BY outlier_score DESC NULLS LAST, views DESC
LIMIT <top_n * 4>;
```

**Hook frameworks competitors use but the user has NOT tested:**
```sql
SELECT hook_structure, count(*) as competitor_uses
FROM public.competitor_content
WHERE hook_structure IS NOT NULL
  AND hook_structure NOT IN (
    SELECT DISTINCT hook_structure FROM public.my_content
    WHERE hook_structure IS NOT NULL
  )
GROUP BY hook_structure
ORDER BY competitor_uses DESC;
```

**Topic gaps:**
```sql
SELECT topic, count(*) as competitor_posts, round(avg(views)::numeric, 0) as avg_views
FROM public.competitor_content
WHERE topic IS NOT NULL
  AND topic NOT IN (
    SELECT DISTINCT topic FROM public.my_content
    WHERE topic IS NOT NULL
  )
GROUP BY topic
HAVING count(*) >= 3
ORDER BY avg_views DESC
LIMIT <top_n>;
```

**Visual format gaps:**
```sql
SELECT visual_format, count(*) as competitor_posts, round(avg(views)::numeric, 0) as avg_views
FROM public.competitor_content
WHERE visual_format IS NOT NULL
GROUP BY visual_format
ORDER BY avg_views DESC;
```

---

## Step 3 — Synthesize

For each section below, distill the SQL output into **prose + 3-5 bullet picks**. Do not dump raw rows — summarize.

For each "specific hook to adapt": include (a) the framework, (b) why it likely worked (in one sentence), (c) a melibuilds.io-voiced rewrite suggestion. Adapt the *structure*, never the wording — copying wording = brand bleed.

---

## Step 4 — Write the brief

Save to:
```
$MELIS_VAULT/content/strategy/competitor-briefs/YYYY-MM-DD-competitor-brief.md
```

Use this structure (preserves the existing 8-section skeleton plus a data-quality note up top):

```markdown
# Competitor Brief — YYYY-MM-DD

**Audience:** [melibuilds | fitness]
**Window:** YYYY-MM-DD to YYYY-MM-DD
**Personal rows analyzed:** N
**Competitor rows analyzed:** N (across M competitors)

## 1. Executive read (do this next)
- The 3-5 highest-leverage patterns worth testing this month.

## 2. Data quality
- Sample sizes, missing fields, anything that should weaken confidence.

## 3. Competitor overview
| Handle | Posts | Avg views | Avg outlier | Breakouts |
|---|---|---|---|---|
| ... |

## 4. Hook framework gaps
Hook frameworks competitors use that the user has NOT tested. Ordered by competitor frequency.

## 5. Topic gaps
High-performing topics competitors own. Ordered by avg views.

## 6. Visual format gaps
Visual formats competitors use effectively. Compared to the user's mix.

## 7. Specific hooks to adapt
For each: framework | why it worked | melibuilds.io-voiced version.

## 8. /ship context (next 3 hooks to test)
3 concrete hook ideas the user can drop straight into `/ship-hooks` as experiment-mode candidates. Each ≤20 words.
```

---

## Step 5 — Log the operation

Append one line to `$MELIS_VAULT/logs/operations.md`:
```
## [YYYY-MM-DD] competitor-analyst | <audience> | brief saved with <N> competitor rows
```

---

## Guardrails

- **Adapt frameworks, not wording.** Copy-pasting a competitor's exact hook line is brand bleed; copy their *structure*.
- **Personal Performance Brief takes priority.** When `/ship-hooks` weighs signals, the user's own data is the primary; this brief is a secondary.
- **Surface confidence honestly.** Small samples (<20 competitor rows total) → say so in section 2.
- **Brand boundary holds.** A fitness competitor's hook never feeds melibuilds output; a melibuilds competitor's hook never feeds fitness output. Filter by `accounts.audience`.

---

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Empty competitor set | No competitors in `accounts` table | Run `/scrape-competitors` first |
| All `hook_type` / `topic` / `visual_format` NULL | Competitor rows scraped but not analyzed | Run `/analyze-content` against competitor rows; it accepts a `--handle` filter |
| Brief is generic / unhelpful | Sample too small | State this in section 2, suggest waiting for more data |
| Supabase MCP errors | Creds missing or wrong project ref | Check `credentials.env` and `.mcp.json` Supabase entry |

---

## Output (return to user)

Tell the user:
1. The brief's path.
2. The single highest-leverage pattern from section 1.
3. *"Next: run `/ship-hooks` with `--secondary-brief <path>` to incorporate these signals into hook generation."*

---

## What this skill does NOT do

- Does not scrape new competitor data (that's `/scrape-competitors`).
- Does not analyze raw video (that's `/analyze-content`).
- Does not generate the user's own Performance Brief (that's `/shortform-analysis`).
- Does not propose word-for-word rewrites of competitor hooks (adapts structure, never copy).
- Does not run without a sit-down's worth of Supabase creds and ≥5 personal posts analyzed.

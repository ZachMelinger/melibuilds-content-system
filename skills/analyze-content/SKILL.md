---
name: analyze-content
description: Analyze Zach's own content across Instagram, TikTok, and YouTube — download, transcribe (Whisper), extract hooks (Claude/GPT), visual analysis (Gemini), and write to Supabase my_content + Airtable. Use when backfilling content analysis or processing new unanalyzed videos.
---

# Analyze Content

Bulk-analyze Zach's short-form content across all platforms: download video, transcribe with Whisper, extract hooks/topics, run visual analysis via Gemini, and update Supabase `my_content` + Airtable. For carousels: download slide images and run vision analysis instead of video transcription.

**Supports:** Instagram, TikTok, YouTube
**Content types:** VIDEO (reels/shorts), CAROUSEL_ALBUM (slide posts)

---

## Schema Contract Check

Before any batch or carousel workflow, verify the live schema matches `internal/automations/content-system/sql/simple-content-schema.sql`.

Expected `my_content` columns: `id`, `airtable_record_id`, `title`, `platform`, `account_handle`, `external_id`, `post_url`, `posted_at`, `status`, `caption`, `transcript`, `spoken_hook`, `text_hook`, `hook_structure`, `topic`, `content_type`, `visual_format`, `call_to_action`, `lead_keyword`, `lead_magnet_url`, `delivery_mode`, `views`, `reach`, `likes`, `comments`, `shares`, `saves`, `raw_data`, `notes`, `metric_updated_at`, `analyzed_at`, `created_at`, `updated_at`.

Do not write Zach's posts to legacy `content`, `content_snapshots`, or `content_with_scores`. Those objects are migration/recovery only.

---

## Prerequisites

API keys must be set in `${MELIS_VAULT:-~/your-vault}/internal/automations/content-system/credentials.env` (or as environment variables):

| Key | Required | Used For |
|-----|----------|----------|
| `OPENAI_API_KEY` | Yes | Whisper transcription |
| `GEMINI_API_KEY` | Yes | Visual analysis (text hook, visual format, audio hook) |
| `ANTHROPIC_API_KEY` | Optional | Hook extraction (falls back to OpenAI GPT-4o-mini) |
| `META_GRAPH_API_TOKEN` | IG only | Instagram video download via Meta Graph API |

**Tools:** `yt-dlp` and `ffmpeg` must be installed (used for TikTok/YouTube download + audio extraction).

**Cost:** ~$0.004/video ($2.75 total for ~700 videos)

---

## Platform Config

| Platform | Account Handle | Download Method | Airtable Table | ID Field |
|----------|--------|----------------|----------------|----------|
| Instagram | `${IG_HANDLE}` (e.g. melibuilds.io or your-legacy-handle) | Meta Graph API | `${AIRTABLE_IG_TABLE_ID:-}` | IG Media ID |
| TikTok | `${TIKTOK_HANDLE}` (defaults to `${IG_HANDLE}`) | yt-dlp | `${AIRTABLE_TIKTOK_TABLE_ID:-}` | Content ID |
| YouTube | `${YOUTUBE_HANDLE}` (defaults to `${IG_HANDLE}`) | yt-dlp | `${AIRTABLE_YOUTUBE_TABLE_ID:-}` | Content ID |

Handle is **required** per invocation — no fitness default. Set `IG_HANDLE=melibuilds.io` for agency posts, `IG_HANDLE=your-legacy-handle` for legacy fitness ingest. All platforms for a given handle write to the **same Supabase `my_content` table** (project `${SUPABASE_PROJECT_REF}` or derived from `${SUPABASE_PROJECT_URL}`), differentiated by `platform` column.

---

## Execution Strategy

**For large batches (20+ videos):** Use the batch script `~/.claude/skills/analyze-content/scripts/batch_analyze.py` instead of spawning individual sub-agents. Run TikTok and Instagram batch scripts in parallel as background commands. The batch script handles everything end-to-end: download, transcribe, GPT hooks, Gemini visual analysis, Supabase + Airtable writes.

**For carousels:** The batch script skips CAROUSEL_ALBUM posts. Process those with sub-agents (1 per carousel, all in parallel).

**For small batches (<20):** Sub-agents are fine.

**After ALL analysis completes (Step 4.5):** Prompt the user for their IG Insights content export CSV to backfill latest metrics. Parse the CSV and batch-update Supabase with canonical metric columns only (`views`, `reach`, `likes`, `shares`, `comments`, `saves`). `setup-database.sql` does not define `follows`.

---

## When Invoked

### Step 1: Check API Keys

Run a quick check that required keys are available:

```bash
python3 -c "
import os
env_path = os.path.expanduser('${MELIS_VAULT:-~/your-vault}/internal/automations/content-system/credentials.env')
keys = {}
if os.path.exists(env_path):
    with open(env_path) as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith('#') and '=' in line:
                k, v = line.split('=', 1)
                keys[k.strip()] = bool(v.strip())
for k in ['OPENAI_API_KEY', 'GEMINI_API_KEY', 'ANTHROPIC_API_KEY', 'META_GRAPH_API_TOKEN']:
    status = 'SET' if keys.get(k) or os.environ.get(k) else 'MISSING'
    print(f'{k}: {status}')
"
```

If OPENAI_API_KEY or GEMINI_API_KEY is MISSING, stop and tell the user to add them to `${MELIS_VAULT:-~/your-vault}/internal/automations/content-system/credentials.env`.

### Step 2: Query Supabase for Unanalyzed Content

Determine which platform(s) to analyze. Default: `tiktok` + `youtube` (IG is already done).

Use Supabase (`execute_sql` or direct Management API, project `${SUPABASE_PROJECT_REF}`):

```sql
SELECT platform, COUNT(*) as unanalyzed
FROM my_content
WHERE account_handle in ('melibuilds.io', 'your-legacy-handle')
  AND analyzed_at IS NULL
GROUP BY platform
```

Tell the user the counts per platform.

If user specifies a platform (e.g., `/analyze-content tiktok`), only process that one.
If user specifies a number (e.g., `/analyze-content 50`), use that as the LIMIT per platform.

### Step 3: Process Content

**For large batches (20+ videos):** Use the batch script. Run platforms in parallel as background commands:

```bash
# TikTok (10 threads)
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py --platform tiktok --threads 10 --limit 200

# Instagram videos (5 threads)
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py --platform instagram --threads 5 --limit 50

# YouTube
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py --platform youtube --threads 10 --limit 500
```

The batch script handles Supabase + Airtable writes, rate limiting, retries, and logging. It skips CAROUSEL_ALBUM posts; process those with sub-agents (see below).

**For carousels:** Spawn 1 sub-agent per carousel, all in parallel. Each sub-agent:

#### 3a. Run the Analysis

**For VIDEO content** (media_type = 'VIDEO' or NULL):

```bash
python3 ~/.claude/skills/analyze-content/scripts/analyze_reel.py \
  --url "VIDEO_URL" \
  --media-id "CONTENT_ID" \
  --caption "CAPTION_TEXT" \
  --platform "PLATFORM"
```

The script outputs JSON to stdout with all analysis fields.

**For CAROUSEL_ALBUM content** (media_type = 'CAROUSEL_ALBUM'):

Skip the video script entirely. Instead, analyze via the carousel pipeline:

1. **Get slide images:** Query the post URL via Apify `apify/instagram-post-scraper` with `{"directUrls": ["POST_URL"], "resultsLimit": 1}` to get `childPosts[].displayUrl` (or `sidecarItems[].displayUrl`) slide image URLs. Download slide 1 (cover) to `/tmp/carousel_CONTENT_ID_slide1.jpg`.

2. **Vision analysis on slide 1:** Send the slide 1 image to Gemini for visual analysis:
   ```
   Prompt: "Analyze this Instagram carousel cover slide. Return ONLY valid JSON:
   {
     \"text_hook\": \"exact on-screen text visible on this slide\",
    \"content_structure\": \"description of graphics, colors, layout, design elements\",
    \"visual_format\": \"Carousel\",
    \"topic_summary\": \"one-sentence summary of the carousel topic\"
   }"
   ```
   Use the Gemini API with the image uploaded as base64 inline data (not file upload -- images are small).

3. **Extract slide text from ALL slides:**
   - **3a.** Keep slide image URLs and extracted slide text in the working JSON payload.
   - **3b.** For EACH slide URL, download to `/tmp/carousel_CONTENT_ID_slideN.jpg` and send to Gemini vision with this prompt:
     ```
     "Analyze this carousel slide and return TWO sections:
     TEXT: Extract ALL text visible on this slide. Every word, preserving line breaks. Headers, subtext, small text — everything.
     VISUAL: Describe everything visual — screenshots, UI mockups, dashboards, charts, diagrams, photos, icons, graphics. Describe the layout, colors (background, accent, text), design style (dark mode, light, editorial, code-editor). Note any creator photos or branding. Be specific about what the screenshot SHOWS (what app, what data, what view)."
     ```
   - **3c.** Parse Gemini response into TEXT and VISUAL sections for each slide.
   - **3d.** Summarize slide text into `text_hook`, visual notes into `content_structure`, and store the full carousel analysis payload inside `raw_media`.

4. **Extract hooks from caption:** Use the same GPT/Claude hook extraction as videos, but pass the caption as the transcript. Set `spoken_hook` to the first 1-2 sentences of the caption.

5. **Build result JSON** with canonical fields. Set `visual_format = 'Carousel'`, `duration_seconds = NULL`, `transcript = caption`.

7. **Clean up:** `rm -f /tmp/carousel_CONTENT_ID_slide*.jpg`

#### 3b. Update Supabase

Parse the script's JSON output. Update the `my_content` table:

```sql
UPDATE my_content SET
  transcript = 'TRANSCRIPT',
  spoken_hook = 'SPOKEN_HOOK',
  hook_structure = 'HOOK_STRUCTURE',
  topic = 'TOPIC',
  content_type = 'CONTENT_TYPE',
  call_to_action = 'CALL_TO_ACTION',
  text_hook = 'TEXT_HOOK',
  visual_format = 'VISUAL_FORMAT',
  raw_data = raw_data || '{"analysis_model": "ANALYSIS_MODEL"}'::jsonb,
  analyzed_at = now()
WHERE id = 'CONTENT_ID'
```

**IMPORTANT:** Escape single quotes in all text fields using `''` (double single-quote) for SQL safety.

#### 3c. Update Airtable

Use the Airtable MCP to update the correct platform table.

- **Base:** `${AIRTABLE_BASE_ID:-}`
- **Instagram table:** `${AIRTABLE_IG_TABLE_ID:-}` (match on `IG Media ID`)
- **TikTok table:** `${AIRTABLE_TIKTOK_TABLE_ID:-}` (match on `Content ID`)
- **YouTube table:** `${AIRTABLE_YOUTUBE_TABLE_ID:-}` (match on `Content ID`)

Use `search_records` to find the record by ID, then `update_records` with these fields:

| Airtable Field | Source |
|----------------|--------|
| Transcript | transcript |
| Spoken Hook | spoken_hook |
| Hook Framework | hook_framework |
| Hook Structure | hook_structure |
| Content Type | content_type |
| Topic | topic |
| Topic Summary | topic_summary |
| Content Structure | content_structure |
| Call to Action | call_to_action |
| Visual Layout | visual_format |
| Text Hook | text_hook |
| Audio Hook | audio_hook |
| Duration | duration_seconds |
| Analyzed | true |

#### 3d. Handle Failures

If the script returns `{"success": false, "error": "..."}`:
- Log the error
- Continue to next video (don't stop the batch)
- Include in final report

### Step 4: Report Results

After all batch scripts + carousel sub-agents complete:

```
## Analysis Complete

**Platforms:** [list]
**Processed:** X/Y videos
**Succeeded:** X
**Failed:** Y (list failures with errors)
**Remaining:** Z unanalyzed videos

**Cost estimate for this batch:** ~$X.XX
```

### Step 4.5: Backfill Metrics from IG Export

**CRITICAL — do this before generating any analysis reports.**

The IG daily poller may miss late metric changes. `my_content` does not define a `follows` column, so only write metrics that exist there.

1. **Prompt the user:** "Can you export your IG content data? Go to Instagram Insights → Content → Export (top right) → select date range → download CSV. Drop it in Downloads and I'll parse it."

2. **Find the CSV** in `~/Downloads/` — it's named like `Oct-01-2025_Apr-06-2026_ACCOUNT_ID.csv` with columns: Post ID, Views, Reach, Likes, Shares, Follows, Comments, Saves.

3. **Parse and batch update Supabase:**
```python
import csv, requests
# Read CSV, for each row: PATCH /rest/v1/my_content?external_id=eq.{Post ID}
# Update: views, reach, likes, shares, comments, saves
```

4. **Report:** "Updated X posts with fresh IG export metrics."

This ensures analysis reports use accurate latest metrics.

---

## Sub-Agent Prompt Templates

**For VIDEO content**, use this prompt:

```
Analyze this {platform} video and update Supabase + Airtable with results.

Video: {url}
Content ID: {content_id}
Caption: {caption}
Platform: {platform}

Steps:
1. Run: python3 ~/.claude/skills/analyze-content/scripts/analyze_reel.py --url "{url}" --media-id "{content_id}" --caption "{caption}" --platform "{platform}"
2. Parse the JSON output
3. If success=true: Update Supabase my_content table (project ${SUPABASE_PROJECT_REF}) with all analysis fields via execute_sql
4. If success=true: Find and update the Airtable record in base ${AIRTABLE_BASE_ID:-}, table {table_id} (match on {id_field} = {content_id})
5. Report: success/failure + any errors

For the Supabase UPDATE, escape single quotes in text with ''.
For Airtable, use search_records to find the record, then update_records.
```

**For CAROUSEL_ALBUM content**, use this prompt:

```
Analyze this {platform} carousel post and update Supabase + Airtable with results.

Post: {url}
Content ID: {content_id}
Caption: {caption}
Platform: {platform}
Media Type: CAROUSEL_ALBUM

Steps:
1. Scrape slide images: Use Apify apify/instagram-post-scraper with {"directUrls": ["{url}"], "resultsLimit": 1} to get childPosts[].displayUrl (or sidecarItems[].displayUrl)
2. Download slide 1 image to /tmp/carousel_{content_id}_slide1.jpg
3. Send slide 1 to Gemini vision API for visual analysis (text on slide, design elements, layout, carousel format)
4. Extract slide text from ALL slides:
   - 4a. Keep all slide image URLs and extracted text in the working JSON payload
   - 4b. For EACH slide URL, download to /tmp/carousel_{content_id}_slideN.jpg and send to Gemini vision:
     Prompt: "Extract ALL text visible on this carousel slide. Return only the text, preserving line breaks. If there are headers, subtext, or small text, include all of them. Do not describe the image — only return the text content."
   - 4c. Summarize slide text into text_hook and visual notes into content_structure
5. Extract hooks/topics from caption using GPT/Claude (same extraction prompt as videos, but use caption as transcript)
6. Update Supabase my_content table (project ${SUPABASE_PROJECT_REF}) with canonical analysis fields:
   - transcript = caption text
   - spoken_hook = first 1-2 sentences of caption
   - hook_structure = extracted hook structure
   - visual_format = 'Carousel'
   - text_hook = on-screen text from Gemini
   - raw_data = existing raw_data plus carousel design description
   - analyzed_at = now()
7. Update Airtable record in base ${AIRTABLE_BASE_ID:-}, table {table_id}
8. Clean up: rm -f /tmp/carousel_{content_id}_slide*.jpg
9. Report: success/failure + any errors

Escape single quotes in text with ''.
```

---

## Batch Script (Walk-Away Mode)

For large backfills, use the batch script directly:

```bash
# Analyze all TikTok + YouTube (default)
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py

# Just TikTok
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py --platform tiktok --threads 10

# Just YouTube
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py --platform youtube --limit 373

# Just Instagram (new unanalyzed)
python3 ~/.claude/skills/analyze-content/scripts/batch_analyze.py --platform instagram
```

---

## Options

| Arg | Example | What |
|-----|---------|------|
| (platform) | `/analyze-content tiktok` | Process only one platform |
| (number) | `/analyze-content 50` | Process N videos per platform instead of default 20 |
| `--skip-visual` | Pass to script | Skip Gemini visual analysis |
| `--oldest` | Query with `ORDER BY posted_at ASC` | Process oldest first |

---

## Supabase Column → Airtable Field Map

| Supabase Column | Airtable Field |
|-----------------|----------------|
| transcript | Transcript |
| spoken_hook | Spoken Hook |
| hook_structure | Hook Structure |
| content_type | Content Type |
| topic | Topic |
| call_to_action | Call to Action |
| text_hook | Text Hook |
| visual_format | (no direct field — use Visual Layout) |
| analyzed_at | Analyzed |

---

## Technical Gotchas (Learned 2026-04-06)

1. **Supabase simple mode uses `my_content.post_url`.** Legacy `content.permalink` is no longer the working surface.

2. **ROUND() on Postgres needs numeric cast.** `ROUND(views::numeric / NULLIF(s.med, 0), 1)` fails because the division returns `double precision`. Fix: `ROUND((views::numeric / NULLIF(s.med::numeric, 0))::numeric, 1)`.

3. **`account_handle` in Supabase matches `${IG_HANDLE}` (no fitness default since 2026-05-23).** For melibuilds.io agency content set `IG_HANDLE=melibuilds.io`; for legacy fitness ingest set `IG_HANDLE=your-legacy-handle`. The batch script reads handle from env per invocation — no script-side hardcoded default.

4. **Batch script skips CAROUSEL_ALBUM.** When `get_media_url()` returns `media_type = CAROUSEL_ALBUM`, the batch script leaves `analyzed_at` null and moves on. Carousels MUST be processed via sub-agents with Apify slide scraping + Gemini vision.

5. **IG poller metrics may lag.** Backfill only canonical metric columns from the IG Insights CSV export. `my_content` does not define `follows`.

6. **Some Airtable records won't exist for recent posts.** Posts from after 2026-03-24 (when Airtable writes were removed from pollers) won't have Airtable records. The batch script logs "AT record not found" — this is expected. Sub-agents should create new records if needed.

7. **Batch script timeout:** TikTok batches of 150+ take ~5-8 min with 10 threads. IG batches of 20-30 take ~2 min with 5 threads. Always run as background commands.

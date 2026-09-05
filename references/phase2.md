# Phase 2: Deep Layer

Runs in the same session immediately after Phase 1 saves the digest. Skip entirely with `--quick`.

## Step A: Parallel Network Requests

Batch independent retrievals using available tools; serialize shared browser state.

**Podcast transcripts** (if `podcasts.depth` is `full`, default):
For each new episode (up to `max_episodes` per podcast, default 3).
Check cache first: `~/no-more-fomo/.cache/pods/{channel}/{episode}/summary.md`

Retrieve an episode's published transcript, native speech transcription or
timestamped captions through an available adapter. Save source URL, language,
caption origin, inspected intervals and missing modalities alongside the summary.
If only title/description is available, keep a metadata-only episode entry.

**Topic Search** (if `topic_search.enabled`, default true):
For each hot topic from step 6.5 (max 5):
```bash
xreach search "TOPIC_NAME" --type top -n 15 --json
```

**Discovery** (if `discovery.enabled`, default true):
For each topic in `papers.topics` config (max 3):
```bash
curl -s "https://s.jina.ai/latest%20TOPIC%20research%202026"
```

## Step B: AI Processing (Serial)

**Podcast structured summaries** — for each episode with transcript:

1. Read transcript from `~/no-more-fomo/.cache/pods/{channel}/{title}/transcript.md`
2. Use supplied speaker identities or corroborated transcript/audio context.
3. Metadata lists guests but does not identify every utterance; retain anonymous labels when uncertain
4. Generate structured summary in configured `language`:

```markdown
**TLDR:** [3 sentences: core thesis, most surprising insight, practical takeaway]

**章节:**
- *[Chapter Title]* — [1-2 sentence summary]

**关键引用:**
> **[Speaker Name]:** "[Short quotation; mark translation/caption-derived status]" [HH:MM:SS]
```

For claims about screens or actions inspect the relevant video intervals; captions
alone support speech only. Missing audio or sampled frames limit coverage.

5. Cache summary to `~/no-more-fomo/.cache/pods/{channel}/{title}/summary.md`

Speaker names stay in original form. Select 2-3 most insightful quotes.

**Topic Search analysis:**
- Filter: `likeCount > 200`, exclude KOLs already in digest
- If >80% overlap with existing tweets, skip
- Extract 2-3 external perspectives → format as `> 社区热议:` blockquote

**Discovery filtering:**
- Deduplicate: remove URLs already in digest
- Only keep technical content (papers, blogs, conference pages)
- Keep max 3 per topic:
```markdown
- **[类型]** [Title] — [summary] | [link](URL)
```
Types: 博客, 会议, 报告, 教程

## Step C: Update Digest File

Read `~/no-more-fomo/YYYY-MM-DD.md` and apply:

1. **Podcasts:** Replace any pending-summary marker with completed analysis or an explicit unavailable/partial status; never leave a fictional running task
2. **Topic Search:** Append `> 社区热议:` blockquote after matching entries
3. **Discovery:** Insert `## 发现` section before Sources line
4. **Update Sources line** to include Phase 2 counts

## Step D: Generate HTML

```bash
bun /path/to/no-more-fomo/scripts/render.js ~/no-more-fomo/YYYY-MM-DD.md
```

Features:
- Three view layouts: newspaper (default), sidebar, grid
- Light/dark theme with system preference
- `中/EN` button navigates between `.html` ↔ `-zh.html`
- render.js supports both English AND Chinese section headings

For `--quick` mode: run this at end of Phase 1.

## Step E: Generate Chinese Translation

Skip if `--no-save` or digest already in Chinese.

1. Read English version (already in memory)
2. Translate: section titles → zh, descriptions → zh, names/links/metrics → keep original
3. Write to `~/no-more-fomo/YYYY-MM-DD-zh.md`
4. Render: `bun /path/to/no-more-fomo/scripts/render.js ~/no-more-fomo/YYYY-MM-DD-zh.md`

Skip with `--en-only`.

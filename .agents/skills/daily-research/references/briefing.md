# Daily Briefing

## Select up to five items

Use the actual run time in the configured time zone. If the same day's briefing already exists and the user has not requested a refresh, reuse that note, its numbering, and any user edits.

1. Select five qualifying items from the preceding 48 hours. Fill any shortfall with qualifying items from the remainder of the preceding seven days. Mark those items **Catch-up**. Exclude future releases and anything older than seven days. If fewer than five qualify, state the verified count and the shortfall.
2. Apply this priority order within each window:
   - Original, peer-reviewed research in high-impact journals or conferences, including Nature, Science, Cell and their sister journals, NEJM, The Lancet, and top venues such as NeurIPS, ICML, ICLR, ACL, EMNLP, CVPR, and MICCAI.
   - arXiv, bioRxiv, or medRxiv preprints with a distinct methodological or empirical contribution.
   - Newly released datasets, benchmarks, open-source tools, or models with a paper, official repository, model card, or official release notes.
   - Other technically meaningful developments, including major consortium data releases or funding and policy changes with direct field impact.
3. Exclude reviews, opinion pieces, and incremental applications without a new method, dataset, or result. Use search results, press releases, news, and blogs for discovery and cite the original research or release directly. Deduplicate versions of the same work and use the verified published version when available.
4. Open each primary source. Verify the exact link, title, release date, version, venue, metrics, and comparison conditions. Use the online publication date, preprint's first submission, or first official release. A revision alone does not reset the date. Use timestamps for time-window boundaries. If a date could cross the 48-hour boundary but is confirmed within seven days, use catch-up. Exclude records whose seven-day eligibility cannot be established.
5. Order final selections by importance to the field, using source priority for ties. Assign one primary category per item. Look across all configured directions without using quotas to fill gaps. Label neighboring work accurately.

## Deliver the briefing

Return Markdown starting with YAML frontmatter and followed by a heading and the main table. Replace the example date and use the current topics:

```yaml
---
date: 2026-01-01
topic: ["LLMs", "Sentence Decontextualization", "Multi-hop QA", "Multimodal LLM Applications"]
type: daily-briefing
tags: [daily-research]
---
```

```markdown
| No. | Category | Headline | Key takeaway | Why it matters | Published | Primary source | Vault note |
| --- | --- | --- | --- | --- | --- | --- | --- |
```

- Give each work a fixed row number and a specific headline. Use one or two sentences for the contribution and the main result, including a verified number when available. State the significance in a short phrase.
- Format publication as `YYYY-MM-DD • Venue/Source`. Identify preprints and append `• Catch-up` to catch-up items.
- Link the primary source in Markdown. Use bare wikilinks in the category and note columns, such as `[[Category - Multi-hop Retrieval]]` and `[[Paper - Short Name - arXiv-ID]]`. Reuse existing note names, including legacy vault names, and use a stable identifier for new notes. Read the naming and vault setup sections in [Obsidian paper ingestion](obsidian.md) as needed. Use `Research` as the filename prefix for non-paper updates. Escape any literal pipe in ordinary table content.
- Follow the table with brief category-grouped details keyed to the same row numbers. Include any shortfall notice and end with a single `Sources checked: ...` line listing the main sources actually searched.
- Save one file per date to `03_Daily_Briefings/YYYY-MM-DD_Daily_Briefing.md` in the configured writable vault. Keep the table available in the delivery message or link to the full briefing. If the vault cannot be written, deliver the complete Markdown and report where it was saved, if applicable. The table's paper links are selection placeholders until a note is ingested.

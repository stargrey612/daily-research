# Daily Briefing

## Identify the briefing and preserve its numbering

Use the actual run time in the configured time zone. For an explicitly requested historical replay, use its stated cutoff and evidence versions available at that cutoff. Identify a briefing by its local date and configured topic set. Compare topics as complete labels, ignoring case, order, duplicate labels, and incidental whitespace. Preserve the display labels in the output. Read both current and legacy notes, checking `topic` frontmatter or an unambiguous explicit topic in the existing note. For the same date and topics, reuse the briefing and the user's edits unless a refresh was requested. In the delivered view of a legacy briefing, show unresolved or empty placeholder links as Unarchived and leave the original note intact until an authorized edit.

A row number applies only within that briefing. On refresh, match surviving rows to the same work by DOI, unversioned arXiv ID, or verified canonical URL. Preserve their numbers, existing valid archive links, and user edits. Give new works numbers above the highest previously assigned. Record removed numbers and titles as retired below the table, and retain retired numbers on later refreshes. A retired number can resolve to its original work if its source is still verifiable. For a legacy briefing whose numbers cannot be retained, record the old numbers and identities with their replacements and resolve ambiguous selections before archiving. A briefing for a different topic set always receives its own numbering.

## Select up to five items

1. Select up to five qualifying items from the preceding 48 hours. Fill any shortfall with qualifying items from the rest of the preceding seven days and label those items **Catch-up**. Exclude future releases and items older than seven days.
2. Apply this priority order within each window:
   - Original, peer-reviewed research in high-impact journals or conferences, including Nature, Science, Cell and their sister journals, NEJM, The Lancet, and venues such as NeurIPS, ICML, ICLR, ACL, EMNLP, CVPR, and MICCAI.
   - Substantive preprints on arXiv, bioRxiv, or medRxiv.
   - Newly released datasets, benchmarks, open-source tools, or models with an official paper, repository, model card, or release note.
   - Other technically meaningful developments, including consortium data releases or funding and policy changes with direct field impact.
3. Exclude reviews, opinion pieces, and applications without a new method, dataset, or result. Use search results and secondary coverage to discover works. Open the primary source and verify the title, exact link, first release date, publication status, and any reported results or comparison conditions. Use the online publication date, the first preprint submission, or the first official release. A revision alone does not reset the date. Deduplicate versions and use the verified published version when available at the cutoff.
4. Use timestamps at the edges of the windows. If a date could cross the 48-hour boundary but is verified within seven days, use **Catch-up**. Exclude works when seven-day eligibility cannot be established. When search or a primary source is unavailable, omit affected entries, state the verified count and shortfall, and list the sources or topics that could not be covered. If no entries can be verified, return the briefing with zero entries and the coverage gaps.
5. Order selections by importance to the field, using source priority for ties. Assign one primary category per item, cover configured topics without quotas, and label neighboring work accurately.

## Deliver or save the briefing

Begin with YAML frontmatter in saved Markdown. Keep field keys stable across output languages. Store dates in the time zone used for the run, and record the cutoff as an ISO timestamp with an offset.

```yaml
---
type: daily-briefing
date: 2022-10-08
topic: ["Multi-hop QA"]
time_zone: UTC
window_end: "2022-10-08T00:00:00Z"
tags: [daily-research]
---
```

Use row numbers, category, headline, key takeaway, significance, publication date and status, primary source, and Vault note. Label preprints and Catch-up rows. Use plain category text unless an existing hub resolves uniquely. Put **Unarchived** (or **未归档** for Chinese output) in the last column until the selected work is archived and its note link resolves. Use a vault-relative wikilink without the extension for an archived note. Escape literal pipes inside Markdown table cells.

Add brief evidence notes keyed by row, any retired numbers, a coverage or shortfall statement, and a `Sources checked` line for sources actually opened or searched. Keep the table visible in the delivery message or link to the saved note.

Save a new briefing in `03_Daily_Briefings/YYYY-MM-DD_Daily_Briefing.md` when that path is free. For a different topic set on the same date, append a short filename-safe topic label before `.md`. Add a numeric suffix if the label collides. Match the date and topics inside the note before reusing any filename, and reuse the existing path on future runs. Use the existing directory and filename for a matched legacy note. If the vault cannot be written, return the complete Markdown and the suggested vault-relative path.

## Worked example using public sources

**Request.** Create a historical multi-hop QA digest as of 2022-10-08 00:00 UTC from the first ReAct and Self-Ask preprints. Keep the source set to these two papers and show the table before archiving anything.

| No. | Category | Headline | Key takeaway | Why it matters | Published | Primary source | Vault note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Multi-hop QA | ReAct interleaves reasoning and retrieval | Uses intermediate reasoning to choose retrieval actions and then uses the observations in later reasoning. | Shows how retrieved evidence can guide later steps. | 2022-10-06 • arXiv preprint | [ReAct v1](https://arxiv.org/abs/2210.03629v1) | Unarchived |
| 2 | Multi-hop QA | Self-Ask decomposes a multi-hop question | Generates follow-up questions before composing a final answer. On 2WikiMultiHopQA, the authors report 40.1% exact match with search versus 30.0% without search for Davinci-002. | Makes failures in subquestions and final composition easier to distinguish. | 2022-10-07 • arXiv preprint | [Self-Ask v1](https://arxiv.org/abs/2210.03350v1) | Unarchived |

Evidence for row 1 comes from the ReAct v1 abstract and its question-answering setting. Evidence for row 2 comes from [Self-Ask v1, Table 1](https://arxiv.org/html/2210.03350v1#S3.T1), which reports results on the same model and dataset. Both first submissions are within 48 hours of the cutoff. Coverage is limited to the two requested records, so two of the usual five items are shown and no Catch-up items are included. Sources checked: arXiv first-version abstracts and submission histories, plus the Self-Ask v1 full text.

**Follow-up request.** Save item 2 from the 2022-10-08 Multi-hop QA briefing in the designated demo vault. Apply [Obsidian ingestion](obsidian.md): create `02_Papers/Multi-hop QA/Paper - Self-Ask - 2210.03350.md`, add one row to its category hub and one to the paper index, and link the saved note back to this briefing. Replace only row 2's Vault note cell with `[[02_Papers/Multi-hop QA/Paper - Self-Ask - 2210.03350]]`. Row 1 remains **Unarchived**.

# Obsidian Paper Ingestion

## Locate the vault and source

Use the vault root configured by the user. All paths here are vault-relative. Match the installed names and reuse the existing overview, category pages, indexes, and paper notes when working with a localized or older vault. Use path-qualified links if shorter names are ambiguous. If the vault cannot be identified or written, deliver the complete Markdown and identify the pending writes.

For a numbered intake request, resolve “today” in the configured time zone and read the saved briefing. Find its existing filename convention, including any legacy briefing directory. Use the already delivered briefing if it was not saved. For direct intake, identify the paper from the supplied title, URL, or PDF and consult its primary source. Ask for clarification only when multiple plausible works or numbered briefings cannot be resolved. If a supplied PDF has no verifiable online source, record the local source label and leave the URL empty.

## Initialize only what is needed

- Use [Research Overview](../assets/00_Research_Overview.md) for a missing overview. Create a category MOC under `01_Categories/` from [Category MOC Template](../assets/Category_MOC_Template.md) when a category first needs a hub. Add its wikilink to the overview. Reuse an existing category when possible. Initial category names can include Methods, Datasets and Benchmarks, Open-Source Tools and Models, Multimodal Applications, Multi-hop Retrieval, and QA Evaluation.
- Use `02_Papers/Paper Index.md` for the overall index. Keep one row per work with note, category, publication date, venue, reading status, and source briefing. Link it from the overview.
- Use `Independent Reading.md` for direct intake. Create it if absent and link it to the overview. Add one link per directly collected work.
- Store editable vault templates in `99_Templates/` if the user requests installation. The packaged templates are sufficient for skill-driven intake.

## Create and connect the note

1. Verify metadata and, when available, read the full paper for methods and results. Deduplicate by DOI, unversioned arXiv ID, canonical URL, and verified preprint-to-publication mappings. Reuse the existing note or unresolved briefing filename. Otherwise use `Paper - Short Name - Stable ID.md` under `02_Papers/<Category>/`. Choose an unversioned arXiv ID, filename-safe DOI, or deterministic hash of the normalized primary URL. Remove Windows-unsafe characters and check for collisions. Apply the same process to a selected non-paper update using the prefix `Research` and the YAML type `research-update`.
2. Fill [Paper Template](../assets/Paper_Template.md). Preserve edits and existing reading status on retry. Record publication date and venue, author findings, experimental conditions, baseline, metric, and source location where supported. Identify abstract-only evidence and leave unknown details pending. Keep the user's personal reflections separate from suggested research ideas.
3. Put the category link and an actual briefing link or `[[Independent Reading]]` in **Graph connections**. Check existing titles, tags, and methods for substantive matches. Add each supported related-paper or topic link with a short reason. Obsidian supplies backlinks to existing related notes. Leave the section empty if there is no supported match.
4. Write or reuse the paper note, then add or reconcile one row per work in the category MOC and index. Ensure the MOC links to the overview and the briefing row links to the correct category and note. Keep briefing numbering and other notes intact. For multiple source briefings, retain each source link. If interrupted, rerun against existing notes and rows to fill gaps without duplication.
5. Confirm the overview, category hub, work, and source links resolve uniquely. Report the resulting paper note and category hub. Graph View can group notes by `path:01_Categories`, `path:"02_Papers/Multi-hop Retrieval"`, and `path:03_Daily_Briefings`. Hide unresolved links to keep unselected shortlist placeholders out of the graph.

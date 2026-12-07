# Daily Research

![Obsidian](https://img.shields.io/badge/Obsidian-Knowledge%20Base-7C3AED?style=flat&logo=obsidian&logoColor=white)
![Markdown](https://img.shields.io/badge/Format-Markdown-000000?style=flat&logo=markdown&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Daily Research is an Agent Skill for tracking academic literature, saving selected works to an Obsidian vault, and turning a week's findings into a research plan. It uses Markdown, YAML frontmatter, and Obsidian wikilinks.

- **Daily briefing.** Target up to five works from the past 48 hours, filling gaps with verified items from the past seven days labeled *Catch-up*. Each item has a publication date, status, and primary source.
- **Selective archiving.** Choose works from the briefing table or supply a title, URL, or PDF. The skill files each selected work by category and updates its category hub, overall index, and source briefing.
- **Optional weekly review.** Compare recent evidence and the closest prior work, then sketch a small experiment with resource assumptions and Go/No-Go criteria.

[Get started](#install-and-verify) · [Worked example](#worked-example) · [What changed in 1.1.0](CHANGELOG.md)

## Install and verify

From the repository, copy the complete [`daily-research` skill folder](.agents/skills/daily-research/) to the project path for your agent. Open a new project session after copying if the skill does not appear.

| Agent | Project location | Verify that it loads |
| --- | --- | --- |
| Codex | `.agents/skills/daily-research/` | Select or invoke `$daily-research`. |
| Claude Code | `.claude/skills/daily-research/` | Run `/daily-research`. |
| Cursor | `.cursor/skills/daily-research/` | In Agent chat, type `/` and select `daily-research`, or ask the agent to use the skill by name. |
| GitHub Copilot | `.github/skills/daily-research/` or `.agents/skills/daily-research/` | In a Copilot surface with Agent Skills support, ask to use `daily-research`. Keep one copy per project. |

For each agent, request a literature digest on one topic, confirm that it opened `references/briefing.md`, and check that the table contains verifiable primary links. To verify the optional write workflow, select one row in a disposable writable vault and check the saved note, category hub, and overall index.

**Agensi.** Connect an MCP-capable agent to Agensi and ask for the listing by name. The agent uses the supporting text and templates supplied with the skill through MCP and fetches any needed files from its package index. The agent uses its enabled tools and permissions. A local checkout is optional. [Agensi loading documentation](https://www.agensi.io/docs/how-agents-load-skills)

## Requirements and first run

The skill needs neither an extra script runtime nor a dedicated API key. For a verified briefing, enable search and primary-page access in your agent. For local archiving, give it a writable Obsidian vault and access to any PDF you want to cite. If public sources cannot be verified, the briefing reports the coverage gaps and includes only verified entries. If the vault cannot be written, the agent returns complete Markdown with suggested vault-relative paths.

Ask your agent to use the skill and provide a topic, time zone, and optional output language. English is the default. `Asia/Shanghai` is a configurable example. You can generate the briefing in chat before setting up a vault.

```text
Use daily-research to create today's literature digest.
Topic: multi-hop question answering and evidence retrieval
Time zone: Asia/Shanghai
Output language: English
```

The example topics also include large language models, sentence decontextualization, and multimodal applications. Supply your own topics and categories for another research field. You can adapt the [paper template](.agents/skills/daily-research/assets/Paper_Template.md) and [category hub template](.agents/skills/daily-research/assets/Category_MOC_Template.md) while keeping stable identifiers and source links.

## Select and archive a work

Find a briefing by its date and topics. For example, ask “Save item 2 from the 2022-10-08 Multi-hop QA briefing.” A number belongs only to its briefing. Refreshes keep numbers attached to the same works and keep retired numbers reserved. Different topics on the same date have their own briefings.

The Vault note column starts as **Unarchived** or **未归档**. Once a selected work is saved and the path is verified, its cell becomes a link. The skill fills blank legacy placeholders when their identity is clear and preserves existing content and reading status. Datasets, tools, and other non-paper releases appear in **Research Updates** sections of the category hub and overall index. Directly archived works can also be found in the independent reading page. In Obsidian Graph View, group notes using `path:01_Categories` and `path:02_Papers`. [Obsidian Graph View](https://obsidian.md/help/plugins/graph)

## Worked example

The example uses public sources and a disposable vault. It replays a historical cutoff so the source versions and dates are easy to verify.

> Create a historical multi-hop QA briefing as of 2022-10-08 00:00 UTC using only the first ReAct and Self-Ask preprints. Verify their dates and show the table. Do not archive any papers yet.

| No. | Category | Headline | Key takeaway | Why it matters | Published | Primary source | Vault note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Multi-hop QA | ReAct interleaves reasoning and retrieval | Alternates reasoning and retrieval actions, then uses the observations in later reasoning. | Retrieved evidence can guide later steps. | 2022-10-06 • arXiv preprint | [ReAct v1](https://arxiv.org/abs/2210.03629v1) | Unarchived |
| 2 | Multi-hop QA | Self-Ask decomposes a multi-hop question | Generates follow-up questions before composing a final answer. On 2WikiMultiHopQA, the authors report 40.1% exact match with search versus 30.0% without search for Davinci-002. | Separates answering each hop from joining the answers. | 2022-10-07 • arXiv preprint | [Self-Ask v1](https://arxiv.org/abs/2210.03350v1) | Unarchived |

Both first versions were within 48 hours of the cutoff. The request limits coverage to two sources, so the briefing contains two of the usual five items. The exact-match figures come from [Self-Ask v1, Table 1](https://arxiv.org/html/2210.03350v1#S3.T1).

> Save item 2 from the 2022-10-08 Multi-hop QA briefing in the demo Obsidian vault I designated. Update the briefing and both indexes.

Saved item 2 as `02_Papers/Multi-hop QA/Paper - Self-Ask - 2210.03350.md`. The note records the method, benchmark, reported result, and a link back to its briefing.

Added one row in each index:

- `01_Categories/Category - Multi-hop QA.md`
- `02_Papers/Paper Index.md`

Updated `03_Daily_Briefings/2022-10-08_Daily_Briefing.md`. Row 2 links to the saved note. Row 1 remains **Unarchived**.

The new note has `type: paper`, `arxiv_id: "2210.03350"`, and `status: to-read`. Its methods section describes how explicit follow-up questions can be sent to search. Its results table records the 40.1% versus 30.0% exact-match comparison on 2WikiMultiHopQA, and **Graph connections** links back to the category and briefing. Running the same archive request again reuses the note and the two index rows.

**Weekly review excerpt.** **Pending resource confirmation · Resources unknown.** ReAct uses intermediate observations to choose its next action. Self-Ask exposes individual hops as follow-up questions. A useful comparison would hold the model, retriever, and evidence budget fixed. On a proposed sample of 100 2WikiMultiHopQA development questions, compare unmodified Self-Ask with a version that checks whether each retrieved passage supports its intermediate answer. Measure exact match and evidence support. A provisional Go decision requires at least a 3-point absolute increase in evidence support and at most a 1-point absolute loss in exact match. Confirm GPU memory and API allowance before running. These are proposed thresholds.

## Optional scheduling

Configure a recurring prompt through a host that supports scheduling. Use an absolute vault path **in your private host configuration** if the scheduled context needs one. Confirm the scheduled agent has the same access to the skill, network, and vault as the interactive agent. The following configuration is an example you can adapt for a weekly review.

```text
Use daily-research for a weekly evidence review and an experiment plan.
Frequency: every Saturday at 09:00
Time zone: Asia/Shanghai
Mode: unattended
Topics: multi-hop question answering and evidence retrieval
Output language: English
GPU model: unknown
GPU count: unknown
GPU memory per device: unknown
API budget: unknown
```

If resources are unknown, an unattended run still delivers the literature comparison and a plan marked **Pending resource confirmation**. The plan lists missing information under **Resources unknown**. The plan is ready for review before any experiment is run.

## Agensi release package

The release ZIP contains these eight files. Paths start at the root of the archive.

```text
SKILL.md
assets/00_Research_Overview.md
assets/Category_MOC_Template.md
assets/Paper_Template.md
references/briefing.md
references/obsidian.md
references/weekly-review.md
LICENSE
```

Take the first seven files from the skill folder and copy `LICENSE` from the repository root. Use the list as the ZIP allowlist and confirm that the archive opens without CRC errors. [Agensi packaging documentation](https://www.agensi.io/docs/packaging)

## Contributing

Open a GitHub issue or pull request to share better prompts, reusable templates, or examples from other disciplines. Use public sources or synthetic notes in examples.

## License

Released under the [MIT License](LICENSE).

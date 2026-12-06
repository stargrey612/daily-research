# Daily Research

![Obsidian](https://img.shields.io/badge/Obsidian-Knowledge%20Base-7C3AED?style=flat&logo=obsidian&logoColor=white)
![Markdown](https://img.shields.io/badge/Format-Markdown-000000?style=flat&logo=markdown&logoColor=white)
![Workflow](https://img.shields.io/badge/Workflow-Codex%20Automated-10B981?style=flat)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Daily Research is a Codex skill for tracking academic literature, saving selected papers to an Obsidian vault, and turning a week's findings into a research plan. It uses Markdown, YAML frontmatter, and native Obsidian wikilinks.

## Example Research Focus

The skill ships with four example topics. Replace them with topics from any discipline, such as computer vision, biomedicine, finance, physics, or the social sciences.

- **Large language models** — Reasoning, hallucination mitigation, and context use.
- **Sentence decontextualization** — Context-independent rewriting and fidelity to the source.
- **Multi-hop question answering** — Evidence retrieval, reasoning chains, and verification.
- **Multimodal LLM applications** — Cross-modal alignment, grounding, and evaluation.

## Key Features

- **Daily briefing.** The target is five items from the past 48 hours. If needed, the skill fills the remaining slots with items from the past seven days labeled *Catch-up*. It reports a shortfall when fewer qualify. It prioritizes peer-reviewed research, substantive preprints, datasets and tool releases, and other technically meaningful developments in that order. Each item includes a verified date and primary link.
- **Selective paper ingestion.** Scan the briefing's Markdown table and ask Codex to save the papers you choose. The skill files each note by category, updates the category hub and overall paper index, and links the note to its source briefing and relevant existing notes. View the connections in Obsidian's native Graph View.
- **Optional weekly review.** Review the previous seven days for open questions, compare the closest prior work, and design a minimal validation plan with Go/No-Go criteria and resource constraints.

## Workflow

```mermaid
flowchart LR
    A[Primary research sources] --> B[Daily briefing table]
    B -->|Select a paper| C[Obsidian paper note and category hub]
    B --> D[Optional weekly review]
    C --> D
    D --> E[Minimal validation plan]
```

## Quick Start

1. **Fork or clone.** Click **Fork** on GitHub if you want your own copy, then copy its HTTPS URL from **Code**. To work from the original repository, use the commands below. If you forked it, substitute your fork's URL.

   ```bash
   git clone https://github.com/stargrey612/daily-research.git
   cd daily-research
   ```

2. **Open the project in Codex and choose a vault.** Open the checkout as your Codex workspace. For linked notes, create or open a vault in Obsidian and give Codex its local folder. A separate vault keeps personal briefings and reading notes out of the project checkout. You can run the briefing in chat before setting up a vault.
3. **Run your first briefing.** Ask Codex to use `$daily-research` with this prompt. Edit the topic and time zone before use. Add the same prompt to a recurring Codex task if you want scheduled runs.

   ```text
   Use $daily-research to create today's research briefing.
   TOPIC: large language models, sentence decontextualization, multi-hop question answering, and multimodal LLM applications
   Time zone: UTC
   ```

### Adapt to Your Own Research Field

1. **Replace `TOPIC` in the prompt.** Enter your topics or research questions. Use the same settings in any scheduled runs.
2. **Choose category hub names.** Tell Codex which categories to use. For example, a biomedicine vault could use *Clinical Trials*, *Methods*, and *Datasets and Cohorts*. Category hubs live in `01_Categories/` and paper notes live under `02_Papers/<Category>/`.
3. **Adjust the templates as needed.** Edit the [paper template](.agents/skills/daily-research/assets/Paper_Template.md) and [category hub template](.agents/skills/daily-research/assets/Category_MOC_Template.md) for field-specific information, such as cohort size, market assumptions, or instrument calibration. Keep the graph links and source metadata so that notes remain connected and traceable.

## Daily Usage

- **Read the briefing.** Open the latest note in `03_Daily_Briefings/` in your vault or read it in Codex.
- **Save a selected work.** Tell Codex “Ingest item 2 from today's briefing” or “Ingest this paper” with a title, link, or PDF. A briefing's wikilinks point to the corresponding notes once ingested. Clicking an unresolved link in Obsidian opens a blank note, while the skill fills the template and updates the indexes.
- **Explore the graph.** In Obsidian's Graph View, color groups using searches such as `path:01_Categories` and `path:02_Papers`. Enable **Existing files only** to hide placeholders for unselected papers. [Obsidian Graph View help](https://obsidian.md/help/plugins/graph)
- **Run a weekly review.** Ask Codex “Use `$daily-research` to review the past seven days for promising research questions.” Set up a separate recurring task if you want a weekly run.

## Repository Structure

```text
.
|-- .gitignore
|-- LICENSE
|-- README.md
`-- .agents/
    `-- skills/
        `-- daily-research/
            |-- SKILL.md
            |-- assets/
            |   |-- 00_Research_Overview.md
            |   |-- Category_MOC_Template.md
            |   `-- Paper_Template.md
            `-- references/
                |-- briefing.md
                |-- obsidian.md
                `-- weekly-review.md
```

To use the skill in an existing Codex project, copy the complete `.agents/skills/daily-research/` folder into that project's `.agents/skills/` directory.

## Contributing

Open a GitHub issue or pull request to share better prompts, reusable Obsidian templates, source-verification improvements, or examples from other disciplines. Include the problem the change addresses and an example using public sources or synthetic notes.

## License

Released under the [MIT License](LICENSE).

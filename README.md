# Automated Research Briefing & Obsidian Knowledge Base

![Obsidian](https://img.shields.io/badge/Obsidian-Knowledge%20Base-7C3AED?style=flat&logo=obsidian&logoColor=white)
![Markdown](https://img.shields.io/badge/Format-Markdown-000000?style=flat&logo=markdown&logoColor=white)
![Workflow](https://img.shields.io/badge/Workflow-Codex%20Automated-10B981?style=flat)

An automated academic literature tracking, knowledge-graph management, and research ideation workflow powered by **Codex** and **Obsidian**.

Designed to eliminate information overload and fragmented reading notes, this repository turns daily frontier paper tracking into a structured, auto-linked Obsidian knowledge base and weekly actionable research plans.

---

## Research Focus

- **Large Language Models (LLMs)** — Reasoning, hallucination mitigation, and context utilization
- **Sentence Decontextualization** — Context-independent rewriting and discourse-level fidelity
- **Multi-hop Question Answering** — Evidence retrieval, reasoning chains, and multi-step verification
- **LLM + Multimodal Applications** — Cross-modal alignment, grounding, and applied multimodal systems

---

## Key Features

### 1. Automated Daily Research Briefing
- **Strict Quality & Time Window**: Curates exactly 5 high-signal items per day published within the last 48 hours (falling back to 7 days marked as *catch-up* if fewer than 5 qualify; never padded with older work).
- **Priority-Ranked Filtering**: Prioritizes peer-reviewed papers in top venues (Nature/Science/Cell, NeurIPS, ICML, ICLR, ACL, EMNLP, CVPR, etc.), strong preprints (arXiv), and notable datasets/benchmarks/open-source releases.
- **Scannable Markdown Tables**: Groups papers by category with key takeaways, significance, verified primary links, and pre-formatted Obsidian wikilinks (`[[Paper - ...]]`) for one-click note creation.

### 2. Obsidian Knowledge Base & Auto-Graph Linking
- **Zero Paid Plugin Dependencies**: Built purely on native Markdown, YAML Frontmatter, and standard Obsidian Wikilinks (`[[...]]`).
- **3-Tier Graph Topology**:
  - `L0 Overview` — Central hub linking all research categories.
  - `L1 Category MOCs` — Dedicated hub notes per topic aggregating papers in that category.
  - `L2 Paper Notes` — Structured notes stored in categorized folders with automatic upward links to their category, source briefing, and related papers.
- **No Orphan Nodes**: Every newly ingested paper automatically updates its category MOC and cross-links to related works, organically growing your Obsidian **Graph View**.

### 3. Weekly Idea Discovery (Every Saturday)
- Synthesizes the past 7 days of frontier papers across all four research directions to surface recurring bottlenecks.
- Generates a grounded, one-page **CCF-A Level Research Plan** following a strict 4-step methodology:
  1. **Scope & Motivation**: Review classic and recent baselines, assumptions, and limitations (strictly separating paper claims from hypotheses).
  2. **Inconsistency Entry Point**: Target concrete failure modes and inconsistencies, verifying inference-time feasibility under real GPU constraints.
  3. **Substantive Difference**: Compare item-by-item against the closest existing paper to ensure genuine novelty rather than rebranding.
  4. **Go/No-Go Minimal Experiment**: Design a lightweight validation plan on open-source baselines and public datasets with clear pass/fail criteria before full-scale training.

---

## Workflow Architecture

```mermaid
flowchart LR
    A[Daily Research Task] -->|5 Verified Papers| B[Categorized Markdown Table]
    B -->|Select High-Value Papers| C[One-Click Paper Ingestion]
    C -->|Auto-Categorize & Wikilink| D[Obsidian Vault & Graph View]
    B -->|Weekly Review| E[Saturday Idea Discovery]
    D -->|Existing Baselines| E
    E -->|4-Step Methodology| F[Go/No-Go Research Plan]

```

---

## Repository Structure

```text
.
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

Open this checkout in Codex and invoke `$daily-research`, or add the skill folder to an existing project's `.agents/skills/` directory. Configure your own local Obsidian vault and use “Run today's briefing” or “Ingest item 2 from today's briefing.”

The daily target is five items. A smaller set is valid when fewer qualify in the seven-day window. Set up schedules separately if you want recurring runs. For a separate vault, keep the checkout as the Codex workspace and point the skill to the vault you already use.

---

## Quick Start

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd <your-repo-name>

```


2. **Open in Obsidian**
* Launch [Obsidian](https://obsidian.md/), select **Open folder as vault**, and choose this repository folder.


3. **Configure Graph View (Optional)**
* Open **Graph View** in Obsidian and add color groups by folder path (e.g., `path:01_Categories`, `path:02_Papers`) to visually distinguish hub nodes and paper categories.


4. **Run Scheduled Codex Tasks**
* **Daily**: Generates today's categorized briefing table and verifies all source links.
* **Saturday**: Reviews the week's papers and outputs a compute-aware, one-page Go/No-Go research plan.



---

## Daily Usage

* **Reading Briefings**: Open the latest daily briefing note in Obsidian to scan the categorized summary table.
* **Ingesting a Paper**: Click any pre-filled `[[Paper - ...]]` link in the table, or instruct Codex to ingest a specific paper (by briefing index, title, or URL). Codex will generate the structured note, file it under the matching category, and update the category MOC links automatically.
* **Customization**: Update the target topics, category names, or note templates directly in your prompts and template files to adapt the workflow to any research domain.

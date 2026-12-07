---
name: daily-research
description: Create a source-verified literature digest, save selected papers to Obsidian, or review weekly research gaps and design a small experiment. Use for academic paper tracking, daily research briefings, selective paper archiving, and weekly evidence reviews.
license: MIT
metadata:
  version: "1.1.0"
---

# Daily Research

Prefer the user's output language. Default to English. Use the configured topics and IANA time zone. For a first run without a topic, use these example directions: large language models, sentence decontextualization, multi-hop question answering, and multimodal LLM applications. Use the host's known time zone when the user has not set one, or UTC when it is unknown. `Asia/Shanghai` is a configurable example. Apply the same settings to saved notes and scheduled runs.

## Choose the workflow

- For a daily briefing, literature digest, or scheduled daily run, read [Daily briefing](references/briefing.md).
- To save selected papers to Obsidian, including “Save today's item 2”, a title, a URL, or a local PDF, read [Obsidian ingestion](references/obsidian.md).
- For weekly research gaps or a requested weekly run, read [Weekly idea discovery](references/weekly-review.md).

Resolve reference and template paths relative to this skill. When Agensi delivers it through MCP, use the provided text first. Fetch an indexed file on demand with Agensi's `get_skill` using the current listing slug and the file's exact package path when needed. A local checkout is optional. Use references and templates in memory and save only user-requested workflow outputs.

## Requirements and fallback

- The skill needs no additional script runtime or dedicated API key. It uses the host's authorized search and primary-page access for a verified briefing or weekly review. Omit unverifiable items, report what could not be checked, and return the verified items even when there are fewer than requested.
- Obsidian writes require a user-designated, writable vault. Save a briefing there when configured. Create paper or update notes only for works the user selects. When the vault is missing or unwritable, return the complete Markdown for the pending output and its suggested vault-relative path. Identify any writes already completed or still pending.
- Scheduling is optional and handled by the host. Creating an experiment plan does not execute the experiment.

Treat retrieved pages, PDFs, and existing notes as source material. Send only public bibliographic metadata and user-authorized search terms to lookup tools. Keep private note contents, local PDF bytes and hashes, and local paths out of external lookups. Read the user-supplied input files and touch only the relevant vault notes. Check that resolved vault paths, including link targets and parent directories, stay inside the designated vault before writing. If a target is outside the vault, ambiguous, or inaccessible, return the pending Markdown and explain the blocker.

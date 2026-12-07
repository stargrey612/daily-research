# Changelog

## 1.1.0 (2026-12-07)

### Added

- Project installation and verification steps for Codex, Claude Code, Cursor, and GitHub Copilot.
- Agensi MCP instructions for loading delivered references and templates, plus an eight-file ZIP manifest.
- A historical ReAct and Self-Ask example covering source verification, selective Obsidian archiving, index updates, and a weekly research proposal.
- Content-based SHA-256 identifiers for local PDFs without a DOI, arXiv ID, or public URL. Research updates have their own note type, tag, and index section.

### Changed

- Daily briefings are matched by date and topics. Refreshes preserve item numbers and keep retired numbers reserved.
- The briefing links to an Obsidian note once it exists. Archiving can complete a blank legacy placeholder, preserve existing user content, and reconcile missing index rows on retry.
- Briefings report gaps in source coverage. When the vault is unwritable, the agent returns the complete Markdown and suggested paths.
- Unattended weekly reviews still deliver a comparison and pilot proposal when compute resources are unknown. They mark the proposal as pending resource confirmation.
- English is the default output language. You can specify another language and time zone for interactive or scheduled runs.

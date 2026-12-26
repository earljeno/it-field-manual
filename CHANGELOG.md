# Changelog

All notable changes to the **IT Field Manual** repository structure, rules, templates, and documentation are recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) conventions using ISO 8601 dates (`YYYY-MM-DD`).

## [Unreleased]

### Added
- Phase 3 initial documentation (both `research-based`, awaiting lab verification):
  - `docs/networking/guides/wireshark-introduction.md` covering Windows/Linux installation, Npcap/non-root capture setup, capture vs. display filters, `tshark`, and troubleshooting.
  - `docs/cybersecurity/guides/wifite2-setup-and-usage.md` covering authorized lab setup, dependencies, installation, flags, troubleshooting, and adapter recovery.
- Phase 1 repository foundation:
  - `README.md` with repository overview, organization, and navigation instructions.
  - `INDEX.md` central documentation catalog with category sections and status legend.
  - `AGENTS.md` permanent operating manual for AI agents maintaining this repository.
  - `CHANGELOG.md` to track repository and documentation history.
  - `.gitignore` to block sensitive files (keys, credentials, packet captures) and editor/OS artifacts.
  - Five reusable templates under `templates/`: `knowledge.md`, `guide.md`, `procedure.md`, `reference.md`, and `lab-note.md`.

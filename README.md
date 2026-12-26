# IT Field Manual

A personal, long-term technical knowledge base covering software, tools, systems, networking, infrastructure, cybersecurity, programming, databases, hardware, and troubleshooting.

This repository is designed to be written and maintained primarily by AI agents under the rules defined in [AGENTS.md](AGENTS.md), and read by a human who may return to any topic months or years later needing accurate, reproducible instructions.

---

## Purpose

- **Reproducibility over memorization:** Return to any documented topic and follow clear, self-contained instructions without rediscovering steps from scratch.
- **Accuracy and honesty:** Distinguish research-based notes from personally tested procedures, cite primary sources, and never fabricate commands or results.
- **Platform-agnostic:** Accommodate any operating system, tool, protocol, or technical discipline without assuming a single stack.
- **Portable Markdown:** Keep all documentation plain, standard Markdown so it works cleanly in VS Code, Antigravity, GitHub, and future tools such as MkDocs Material.

---

## How Documentation Is Organized

Documentation uses five distinct, interconnected types, each with a matching subdirectory and template:

| Type | Subdirectory | Template | Purpose |
| :--- | :--- | :--- | :--- |
| **Knowledge** | `knowledge/` | [knowledge.md](templates/knowledge.md) | Explanations of concepts, protocols, architectures, and mechanisms. |
| **Guide** | `guides/` | [guide.md](templates/guide.md) | End-to-end instructions to learn, install, configure, and use a tool or technology. |
| **Procedure** | `procedures/` | [procedure.md](templates/procedure.md) | Focused, repeatable, sequential tasks (install, configure, deploy, restore). |
| **Reference** | `references/` | [reference.md](templates/reference.md) | Quick-lookup sheets for commands, parameters, flags, and protocol tables. |
| **Lab Note** | `lab-notes/` | [lab-note.md](templates/lab-note.md) | Records of experiments, actual configs, errors, troubleshooting, and lessons learned. |

Top-level technical categories live under `docs/`:

```text
it-field-manual/
├── README.md          # Repository overview and navigation guide
├── INDEX.md           # Central catalog of all documentation
├── AGENTS.md          # Permanent operating manual for AI maintainers
├── CHANGELOG.md       # Record of structural and documentation changes
├── .gitignore         # Prevents committing secrets, captures, and OS/editor noise
│
├── templates/         # Reusable templates for all five documentation types
│   ├── knowledge.md
│   ├── guide.md
│   ├── procedure.md
│   ├── reference.md
│   └── lab-note.md
│
├── docs/              # Created on demand as documents are added
│   ├── networking/
│   ├── linux/
│   ├── windows/
│   ├── cybersecurity/
│   ├── infrastructure/
│   ├── programming/
│   ├── databases/
│   └── hardware/
│       ├── knowledge/
│       ├── guides/
│       ├── procedures/
│       ├── references/
│       └── lab-notes/
│
└── assets/            # Created on demand for images, diagrams, and attachments
    ├── images/
    ├── diagrams/
    └── attachments/
```

> **Note:** Empty category and asset directories are intentionally omitted until the first file for that directory is added, keeping the repository clean and tracked cleanly by Git.

Not every topic needs all five documentation types. Place each document in the single primary category where you would look for it first, and cross-link related documents instead of duplicating content.

---

## How to Navigate

1. Start at [INDEX.md](INDEX.md) to browse all documented topics grouped by category and type.
2. Follow **Related Documentation** links at the bottom of each document to jump between concepts, guides, procedures, references, and lab notes.
3. Check each document's YAML frontmatter (`status` and `last_verified`) before relying on commands or version-sensitive instructions.
4. Use editor full-text search (VS Code / Antigravity) across `docs/` to find specific commands, flags, error messages, or terms.

---

## How Documentation Is Maintained

- **AI-maintained:** When asking an AI agent to document or update a topic, point it to [AGENTS.md](AGENTS.md) (many coding agents load it automatically).
- **Verification statuses:** Every document carries one of four statuses: `research-based`, `tested`, `partially-tested`, or `needs-review`.
- **Change history:** Meaningful structural and documentation updates are logged in [CHANGELOG.md](CHANGELOG.md).
- **Security:** Even though this repository is private, never store passwords, API keys, private keys, tokens, Wi-Fi credentials, raw packet captures, or unredacted sensitive configs.

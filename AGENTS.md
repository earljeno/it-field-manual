# AGENTS.md — AI Operating Manual

This file is the permanent operating manual for any AI agent creating, updating, or reviewing documentation in **IT Field Manual**.

Read and follow these rules on every task in this repository.

---

## 1. Mission & Audience

- **Owner / Reader:** An IT student who learns by doing—installing software, configuring systems, experimenting, and troubleshooting.
- **Maintainer:** AI agents write and maintain the documentation; the human primarily reads it and executes instructions.
- **Primary goal:** **Reproducibility.** The reader should be able to return to any document months or years later, having forgotten the topic completely, and understand both *what* to do and *why* without asking an AI to re-explain every step.
- **Scope:** Technology-agnostic personal reference covering any OS, tool, platform, or IT discipline. Do not assume all documentation is Linux, networking, or cybersecurity.

---

## 2. Repository Architecture

```text
it-field-manual/
├── README.md          # Repository overview and navigation
├── INDEX.md           # Central catalog (must stay in sync with docs/)
├── AGENTS.md          # This file
├── CHANGELOG.md       # Notable structural and documentation changes
├── .gitignore         # Blocks secrets, captures, and OS/editor files
├── templates/         # Canonical templates for the 5 document types
├── docs/<category>/<type>/   # Created on demand when adding files
└── assets/{images,diagrams,attachments}/  # Created on demand
```

### Canonical Categories (`docs/<category>/`)

| Category | Scope |
| :--- | :--- |
| `networking` | Protocols, routing, switching, wireless, DNS, packet analysis, tunneling |
| `linux` | Distributions, shell, systemd, packages, storage, permissions, administration |
| `windows` | Windows OS, PowerShell, Active Directory, services, WSL, administration |
| `cybersecurity` | Authorized assessments, defensive analysis, hardening, threat concepts, security tools |
| `infrastructure` | Containers, virtualization, CI/CD, IaC, reverse proxies, monitoring, backups |
| `programming` | Languages, frameworks, Git, testing, debugging, scripting, software patterns |
| `databases` | SQL, NoSQL, schema design, indexing, backups, replication, administration |
| `hardware` | Adapters, servers, storage devices, networking gear, firmware, compatibility |

Do **not** create empty category or type directories ahead of time. Create `docs/<category>/<type>/` only when adding the first document to it. Do not invent duplicate categories; propose a new top-level category to the user only when a topic genuinely does not fit any existing one.

### Documentation Types (`<type>/`)

Each type maps 1:1 to a subdirectory and a template:

| Type | Subdirectory | Template | Use When |
| :--- | :--- | :--- | :--- |
| `knowledge` | `knowledge/` | `templates/knowledge.md` | Explaining concepts, protocols, architectures, or how something works. |
| `guide` | `guides/` | `templates/guide.md` | Teaching how to install, configure, understand, and use a tool or technology end-to-end. |
| `procedure` | `procedures/` | `templates/procedure.md` | Giving focused, repeatable sequential steps for one specific task. |
| `reference` | `references/` | `templates/reference.md` | Providing quick-lookup command lists, flags, parameters, or tables. |
| `lab-note` | `lab-notes/` | `templates/lab-note.md` | Recording actual experiments, environments, errors, troubleshooting, and lessons learned. |

Do **not** force every topic into all five types. Place a document in the single primary category where the reader would look for it first, and cross-link related docs from other categories.

---

## 3. Naming Conventions

- **Directories and filenames:** lowercase `kebab-case`, ASCII letters, digits, and hyphens only (no spaces, underscores, or uppercase).
  - Good: `docs/networking/guides/wireshark-introduction.md`
  - Good: `docs/networking/lab-notes/2026-12-26-wireless-adapter-compatibility.md`
  - Bad: `Wireshark Guide.md`, `wifite2_setup.md`
- **Lab notes:** Prefix with `YYYY-MM-DD-` when documenting a specific dated experiment or troubleshooting session.
- **Evergreen docs** (`knowledge`, `guide`, `procedure`, `reference`): Do **not** include dates in the filename.
- **Assets:** Store under `assets/images/<category>/`, `assets/diagrams/<category>/`, or `assets/attachments/<category>/` using descriptive `kebab-case` names prefixed with the topic slug (e.g., `assets/images/networking/wireshark-filter-bar.png`).

---

## 4. Metadata & Verification Conventions

Every document under `docs/` must start with clean YAML frontmatter matching its template. Standard fields:

```yaml
---
title: "Human-Readable Title"
category: networking          # matches docs/<category>/
type: guide                   # knowledge | guide | procedure | reference | lab-note
platform:                     # OS or platform(s), e.g., [linux, windows] or [platform-agnostic]
  - linux
software_version: ""          # specific version documented; omit if not applicable
status: research-based        # research-based | tested | partially-tested | needs-review
created: YYYY-MM-DD
last_verified: ""             # YYYY-MM-DD when actually verified; leave blank if untested
references:
  - title: "Official Documentation Title"
    url: "https://example.com/docs"
---
```

Rules:
- Omit irrelevant fields (for example, `software_version` on a protocol concept like DNS) rather than filling them with fake values.
- Use ISO 8601 dates (`YYYY-MM-DD`).

### Verification Status Definitions

| Status | Meaning | Rule |
| :--- | :--- | :--- |
| `research-based` | Derived from official docs and research, **not** personally executed. | Default for newly authored guides/procedures without user execution evidence. |
| `tested` | Executed and verified end-to-end. | Use **only** after the user explicitly confirms execution or provides reliable execution evidence. |
| `partially-tested` | Some steps verified; others remain research-based. | Clearly mark inside the document which steps are tested and which are not. |
| `needs-review` | Previously documented instructions may be outdated or broken. | Explain briefly at the top of the document what needs re-verification. |

**Never** mark a document as `tested` or claim the user ran a command successfully without explicit confirmation or reliable evidence.

---

## 5. Internal Linking Conventions

- Use **relative Markdown links** so links work on GitHub, in VS Code, and in static site generators (e.g., MkDocs Material):
  - Same directory: `[Related Guide](./other-guide.md)`
  - Across categories/types: `[TCP vs UDP](../../networking/knowledge/tcp-vs-udp.md)`
  - From root (`README.md`, `INDEX.md`): `[Wireshark Guide](docs/networking/guides/wireshark-introduction.md)`
  - To assets from `docs/<category>/<type>/<file>.md`: `../../../assets/images/<category>/<file>.png`
- Do **not** use `file://` URLs or machine-specific absolute paths inside repository documents.
- Do **not** use wiki-links (`[[...]]`) because standard GitHub and MkDocs rendering do not resolve them reliably without plugins.
- Cross-link related documents instead of duplicating full explanations.

---

## 6. Research Standards

1. Prefer official documentation, official GitHub repositories, RFCs/standards, and vendor documentation as primary sources.
2. Use reputable secondary sources (well-maintained blogs, textbooks, Stack Overflow/vendor forums) only when official docs are insufficient, and note the source type when relevant.
3. Include source links for important technical claims, compatibility statements, and procedures.
4. Check whether documented commands, flags, and instructions are current for the stated `software_version`.
5. **Never fabricate** commands, flags, options, configuration syntax, output samples, test results, or hardware compatibility claims.
6. Clearly distinguish **established facts**, **assumptions**, and **recommendations**.

---

## 7. Writing Standards

1. Use clear, technically accurate English.
2. Write for someone who may have forgotten the topic entirely.
3. Define unfamiliar terminology briefly on first use (or link to an existing `knowledge` document).
4. Use numbered steps for sequential procedures.
5. Explain what important commands do—do not dump unexplained command blocks.
6. State prerequisites **before** asking the reader to execute commands.
7. Include expected results and how to verify success.
8. Include troubleshooting sections where failure modes are common or non-obvious.
9. Link related documentation in a **Related Documentation** section.
10. Avoid fluff, filler introductions, and unnecessary repetition.

---

## 8. Command Documentation Standards

Whenever presenting a command in a guide or procedure (adapt proportionally for terse reference tables):

- **Purpose:** What the command accomplishes.
- **Where to run:** Shell/context (e.g., Linux terminal, PowerShell as Administrator, inside container).
- **Prerequisites:** Required privileges (`sudo`, Admin), packages, or prior steps.
- **Command:** Clean, single-purpose code block with the right language tag (`bash`, `powershell`, `yaml`, `text`).
- **Argument breakdown:** Brief explanation of important flags and placeholders.
- **Expected output / Verification:** What success looks like, or the follow-up command to verify.
- **Warnings:** Clearly call out destructive, irreversible, network-disrupting, or privileged commands and their consequences.

Do **not** combine multiple unrelated commands into one unexplained code block.

---

## 9. Security & Ethics Standards

Although this is a private repository, treat all committed content as sensitive:

- **Never commit:**
  - Passwords or passphrases
  - API keys, tokens, or personal access tokens
  - Private SSH/TLS keys
  - Wi-Fi credentials or PMKs/hashes
  - Raw or sensitive packet captures (`.pcap`, `.pcapng`, `.cap`)
  - Unredacted personal, institutional, or client configurations, public IPs, MAC addresses, or internal hostnames when sensitive
- Always use clear placeholders (e.g., `<TARGET_IP>`, `<INTERFACE_NAME>`, `<API_KEY>`, `<WIFI_SSID>`).
- **Cybersecurity scope:** Focus strictly on authorized security assessments, controlled home/academic laboratories, defensive analysis, and educational explanations. Never assume or imply a tool should be used against networks or systems without explicit authorization. Include an authorization reminder in offensive/dual-use security tool guides.

---

## 10. AI Maintenance Workflow

### When Asked to Document a Topic

1. Clarify the requested topic, intended outcome, and target platform/version if ambiguous.
2. Inspect the existing repository (`INDEX.md` and relevant `docs/` paths) before creating anything.
3. Research using official and reliable primary sources.
4. Select the correct documentation type (and check whether an existing document should be updated instead of creating a new one).
5. Check for existing related documents to link and avoid duplication.
6. Create or update the document using the matching file in `templates/`.
7. Add verified references and relative cross-links.
8. Update `INDEX.md` (and `CHANGELOG.md` for significant additions/changes).
9. Verify relative internal links, YAML frontmatter consistency, placeholder hygiene (no real secrets), and Markdown formatting.
10. Summarize what was created or changed, noting verification status and anything the user should test or review.

### When Given Terminal Output, Screenshots, Errors, or Lab Observations

1. Analyze the supplied evidence carefully.
2. Determine whether it belongs in an existing guide/procedure (correction or verification update) or a new/updated `lab-note`.
3. Update the relevant document(s), preserving still-valid prior findings.
4. Update `status` and `last_verified` **only** for the steps actually covered by the evidence.
5. Clearly distinguish observed results from assumptions or inferred explanations.

---

## 11. Portability & Future Compatibility

Keep documentation platform-independent so the repository can later adopt:
- MkDocs Material or another static documentation site generator
- Automated link checking and Markdown linting
- Full-text search and metadata validation
- Selective sanitization for public publishing

Stick to standard GitHub Flavored Markdown, standard YAML frontmatter, and relative links. Do not add site-generator configuration or build tooling unless explicitly requested.

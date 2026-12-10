# `project-seed` Architecture

This document describes the internal architecture of the **`project-seed`** template repository itself. Downstream hydrated projects receive their own starter architecture file rendered from `.seed/templates/architecture.md.tmpl`.

## 1. Design Goals

- **Write once, run across 4 harnesses x 4 model families:** Canonical configuration lives in `.seed/` and compiles into native harness files on demand.
- **Zero-dependency core:** Every script in `.seed/`, `.agents/tools/`, and `tests/` runs on stock Python 3.11+ with no `pip install`.
- **Lazy, compact context:** Default 0 active MCP servers (Code Mode first via CLI tools exposing `--describe`), flat discoverable skills in `.agents/skills/<name>/SKILL.md`, and a strict `<= 24 KB` ceiling on `AGENTS.md` and every rule file.
- **Safe evolution:** Upstream template improvements propagate downstream via `.seed/scripts/sync_seed.py` guided by `.seed/manifest.json` without overwriting project-owned files.

## 2. Layered Structure

| Layer | Location | Ownership | Role |
| :--- | :--- | :--- | :--- |
| Meta-rules & Docs | `AGENTS.md`, `README.md`, `BOOTSTRAP_PROMPT.md`, `docs/` | Repo-specific (replaced/rendered in downstream) | Governance and onboarding |
| Canonical Registry | `.seed/capabilities.json`, `.seed/policies/security.json` | Project-owned after hydration (`security.json` upstream) | Sandbox, approval, skills, CLI tools, MCP definitions, security rules |
| Templates & Overlays | `.seed/templates/*.tmpl`, `.seed/model-profiles/*.md` | Upstream-managed | Project `AGENTS.md`, `docs/architecture.md`, `.gitignore`, model overlays |
| Compiler Engine | `.seed/adapters/`, `.seed/scripts/` | Upstream-managed | Compatibility checks, TOML/YAML writers, harness compilation, verification, upstream sync |
| Capabilities | `.agents/skills/`, `.agents/tools/` | Mixed (starter skills upstream; custom skills/tools project-owned) | Agent skills and Code Mode CLI tools |
| Derived Adapters | `.codex/`, `CLAUDE.md`, `.claude/`, `.mcp.json`, `.agents/rules/`, `.agents/mcp.json`, `.dsh/` | Generated & gitignored | Harness-native runtime configuration |

## 3. Lifecycle Flows

### Hydration (`hydrate.py`)
1. Validates `(harness, model, allow_proxy)` against `compat.py`.
2. Renders `.seed/templates/AGENTS.md.tmpl` -> `AGENTS.md` with model overlay enclosed in `<!-- SEED:MODEL_OVERLAY:START/END -->`.
3. Renders `.seed/templates/architecture.md.tmpl` -> `docs/architecture.md` and `.seed/templates/gitignore.tmpl` -> `.gitignore` with `# SEED:ADAPTERS:START/END`.
4. Compiles the target harness adapter and writes state to `.seed/seed.json`.

### Idempotent Adapter Sync (`hydrate.py --sync-adapters`)
1. Reads existing `.seed/seed.json` (applying optional `--harness`, `--model`, `--allow-proxy` overrides).
2. Removes previously generated files if the harness changed (strictly limited to `seed.json["generated_files"]`).
3. Replaces **only** the `SEED:MODEL_OVERLAY` block in `AGENTS.md` and `SEED:ADAPTERS` block in `.gitignore`.
4. Recompiles adapters without modifying project files, `docs/architecture.md`, or `.git/`.

### Upstream Sync (`sync_seed.py`)
1. Loads `.seed/manifest.json` (`upstream_paths` and `protected_paths`).
2. Fetches upstream files from a local path (`--source`) or Git remote (`--remote`, `--ref`).
3. Shows unified diffs by default (dry-run); with `--apply`, updates only upstream paths while strictly skipping protected project files.

### Verification (`verify.py`)
Enforces the Definition of Done in both `template` and `project` modes: valid JSON/TOML/YAML artifacts, AST-checked stdlib-only imports, flat skill layout and frontmatter integrity, CLI `--describe` contracts, `<= 24 KB` rule limits, secret scanning, and gitignore coverage.

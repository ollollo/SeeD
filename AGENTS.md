# AGENTS.md — Development Rules for `project-seed`

> **Meta-level boundary:** This file governs development of the **`project-seed` template repository itself**.
> The `AGENTS.md` template for newly hydrated downstream projects lives at `.seed/templates/AGENTS.md.tmpl`.

## Architectural Invariants (Non-Negotiable)

1. **Zero external dependencies in core:** Everything under `.seed/`, `.agents/tools/`, and `tests/` MUST use only the Python 3.11+ standard library (`tomllib`, `json`, `unittest`, `pathlib`, `ast`, etc.). Never add `requirements.txt`, `PyYAML`, `click`, or third-party imports to the core engine.
2. **Meta-level separation:** Keep template-authoring rules here (`AGENTS.md`) and downstream project rules strictly in `.seed/templates/AGENTS.md.tmpl`. Never merge the two.
3. **Flat skills directory:** Every bundled skill MUST reside at `.agents/skills/<skill-name>/SKILL.md` with no nested grouping folders (no `core/` or `local/`). Upstream ownership is tracked exclusively in `.seed/manifest.json`.
4. **Strict `SKILL.md` frontmatter:** Every `SKILL.md` MUST begin with YAML frontmatter whose `name` matches `^[a-z0-9]+(-[a-z0-9]+)*$` and is character-for-character identical to its parent directory name, plus a concise `description`.
5. **Single source of truth & lazy context:**
   - `.seed/capabilities.json` is the canonical registry of sandbox/approval policies, skills, CLI tools, and MCP servers.
   - Harness configs (`.codex/`, `CLAUDE.md`, `.claude/`, `.mcp.json`, `.agents/rules/`, `.agents/mcp.json`, `.dsh/`) are derived build outputs compiled by `hydrate.py` and gitignored.
   - Default active MCP servers in the template MUST remain `0` (Code Mode first).
   - `AGENTS.md` and every rule file MUST stay `<= 24576` bytes (24 KB).
6. **Security & idempotency:**
   - Zero hardcoded secrets in any tracked file; reference env variable names only.
   - `hydrate.py --sync-adapters` MUST be idempotent and preserve user edits in `AGENTS.md` (outside `SEED:MODEL_OVERLAY` markers), `docs/architecture.md`, `.gitignore` (outside `SEED:ADAPTERS` markers), and `.git/`.
   - Cross-platform support: all scripts and tests MUST pass on both Ubuntu and Windows (Python 3.11+).

## Workflow for Changes

1. Read `docs/architecture.md` and `.seed/manifest.json` before modifying engine contracts.
2. When adding or moving upstream files, update `.seed/manifest.json` accordingly.
3. When adding a new adapter or changing serialization, preserve stdlib round-trip verification (`tomllib.loads` for TOML, strict YAML validation for YAML, `json.loads` for JSON).
4. Record significant architectural decisions as ADRs in `docs/decisions/` using `docs/decisions/000-template.md`.

## Definition of Done

Before finishing any change to `project-seed`, run both checks and ensure exit code `0`:

```bash
python .seed/scripts/verify.py
python -m unittest discover -s tests -p "test_*.py" -v
```

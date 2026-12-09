# agents-kit

Modular, token-efficient multi-agent workflow kit for software repositories. Separates reusable engineering procedures (`.agents/kit/`) from persistent project memory (`.agents/context/`) and task execution artifacts (`.agents/work/`).

## Installation

Clone temporarily into your target repository, run `install.sh`, and delete the temporary clone:

```bash
git clone <your-repo-url> /tmp/agents-kit
bash /tmp/agents-kit/scripts/install.sh --provider antigravity
rm -rf /tmp/agents-kit
```

### Installer Options

| Flag | Default | Description |
| --- | --- | --- |
| `--provider <name>` | `antigravity` | Target provider (`antigravity`, `claude`, `deepseek`, `opencode`). |
| `--target <dir>` | `$(pwd)` | Target project directory. |
| `--with-tools` | `false` | Installs `graphifyy` via `uv` if missing, and runs `graphify hook install` (writes a `.git` hook). |
| `--readonly-kit` | `false` | Marks `.agents/kit/` read-only (`a-w`) after installation. |
| `--force` | `false` | Overwrites existing `AGENTS.md`, `CLAUDE.md`, `adapters.env`, and `.agents/context/*.md`. |
| `--no-adapters` | `false` | Skips generating provider agent files via `sync-adapters.sh`. |

The provider can also be passed positionally (`bash install.sh claude`). When `--provider` is omitted, the provider resolves from the `AGENTS_PROVIDER` environment variable, then `.agents/adapters.env`, then `.agents/.provider`, then defaults to `antigravity`.

## Architecture & Directory Layout

```text
agents-kit/
├── agents/                 # 8 specialized roles (reasoning & fast tiers)
│   ├── orchestrator.md     # Triage, Greenfield bootstrap, Human Gates, handoff audit
│   ├── product-ux.md       # User stories, scope cuts, and 4-state UI specs
│   ├── architect.md        # API contracts, DB schema plans, and concise ADRs
│   ├── backend.md          # Domain logic, APIs, persistence, and unit tests
│   ├── frontend.md         # Accessible, responsive UI using design tokens
│   ├── qa.md               # Integration, E2E, and regression verification
│   ├── security.md         # Continuous AppSec, auth, dependency, and config audit
│   └── reviewer.md         # Final git diff audit, context sync, and CHANGELOG update
├── rules/
│   ├── ponytail.md         # Anti-overengineering decision ladder (lite / full / ultra)
│   └── ux-principles.md    # Spatial laws, 4 async states, and binary UI audit gate
├── skills/
│   ├── bootstrap-context/  # Scans existing repos to populate .agents/context/
│   └── unslop/             # Surgical git diff cleanup before handoffs and reviews
├── scripts/
│   ├── install.sh          # Project installer (existing vs. Greenfield detection)
│   └── sync-adapters.sh    # Maps abstract model_tier ports to provider agent files
└── templates/
    ├── AGENTS.md           # Master router and mandatory human execution gates
    ├── CLAUDE.md           # Entrypoint delegating to @AGENTS.md
    ├── adapters.env        # Optional model port configuration
    ├── context/            # 7 persistent project memory templates
    └── work/plan.md        # Task execution plan and <=15-line handoff template
```

## Execution Lanes

1. **Express Lane:** 1–2 files, isolated bug fixes, or minor UI tweaks. Runs `backend` or `frontend` directly -> `unslop` + checks (plus `security` if auth, permissions, external inputs/webhooks, sensitive data, or dependencies change). No `.agents/work/` folder is created.
2. **Standard Lane:** Features fitting existing architecture and DB schema. Creates `.agents/work/<YYYY-MM-DD>-<slug>/plan.md` -> `product-ux` -> **[Human Gate 1]** -> `backend` / `frontend` -> `unslop` + checks -> conditional `security` -> `reviewer`.
3. **Full Lane:** New domains, DB schema migrations, external integrations, or Greenfield builds. Runs `orchestrator` -> `product-ux` -> **[Human Gate 1]** -> `architect` -> **[Human Gate 2]** -> `backend` -> `frontend` (sequential on a shared working tree; run parallel only when isolated git worktrees are active) -> `qa` -> `security` -> `reviewer`.

## How to Invoke (Subagent Entrypoints)

CLI harnesses enforce a **1-level subagent limit** (a specialist subagent cannot spawn another subagent directly), so the entrypoint determines the whole workflow:

* **Express tasks (1–2 files):** Invoke `@backend` or `@frontend` directly.
* **Standard / Full tasks:** Always invoke `@orchestrator` as the top-level coordinator so it creates `.agents/work/<YYYY-MM-DD>-<slug>/plan.md`, dispatches specialists sequentially, and enforces Human Gates 1 and 2.
* **Resuming across sessions:** Invoke `@orchestrator continue .agents/work/<YYYY-MM-DD>-<slug>/plan.md` to resume automatically from the `Next Agent` recorded in the plan header.

## Model Ports (`adapters.env`)

Agents declare an abstract `model_tier` instead of hardcoded model IDs:

* **`reasoning`:** `orchestrator`, `product-ux`, `architect`, `security`, `reviewer`
* **`fast`:** `backend`, `frontend`, `qa`

Configure `MODEL_REASONING` and `MODEL_FAST` via environment variables or `.agents/adapters.env`, then run `bash .agents/kit/scripts/sync-adapters.sh`. When unset, `model:` is omitted so the host tool uses its default model.

### Access Scope (`access_scope`)

Audit-only roles (`product-ux`, `architect`, `security`, `reviewer`) declare `access_scope: docs-only` in their frontmatter: they write only documentation and reports under `.agents/` (including `.agents/context/CHANGELOG.md`), never application code. `qa` keeps full write access because it authors integration/E2E tests in the project test path.

`sync-adapters.sh` strips the internal `access_scope:` tag for providers without path-level permissions (`antigravity`, `claude`, `deepseek`) and translates it into a native `permission.edit` block for `opencode`.

### Provider Output Paths

`antigravity`, `claude`, and `deepseek` all write agent files to `.claude/agents/`; only the `.agents/.provider` marker differs. `opencode` writes to `.opencode/agent/` and warns when a model id is not in `provider/model` form.

## Recommended `.gitignore`

Keep `.agents/context/` committed as shared project memory, and ignore the ephemeral kit engine, the local provider marker, and the sync manifest:

```gitignore
.agents/kit/
.agents/.provider
.agents/.synced-agents
# Optional: ignore task work logs if you prefer not to commit them
# .agents/work/
```

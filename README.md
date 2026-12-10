# AGENTS-KIT

Agents-kit provides reusable agent roles, engineering rules, skills, and project templates for software repositories. Its installer copies the kit into a target project while preserving project-specific context and configuration. The workflow supports Express, Standard, and Full task lanes.

## Tech Stack

- Markdown for agent instructions, rules, skills, and templates.
- Bash for installation, updates, uninstallation, and provider adapter generation.
- Git for source distribution and updates.

## Architecture & Directory Structure

```text
agents-kit/
├── agents/                 # Orchestration, product/UX, architecture, build, QA, security, and review roles
├── rules/                  # Engineering and UX guardrails
├── scripts/
│   ├── install.sh          # Install or refresh the kit in a target project
│   ├── update.sh           # Update an existing installation from the configured Git source
│   ├── uninstall.sh        # Remove the kit, optionally including project context
│   └── sync-adapters.sh    # Generate provider-specific agent files
├── skills/
│   ├── bootstrap-context/  # Populate project context from verified repository facts
│   ├── readme-generator/   # Generate modular, evidence-based README files
│   └── unslop/             # Review and clean the current change diff
└── templates/
    ├── AGENTS.md           # Project agent router
    ├── CLAUDE.md           # Claude entry point
    ├── adapters.env        # Optional provider and model settings
    ├── context/            # Project context starter files
    └── work/               # Standard task plan and Express daily-log templates
```

The installer places reusable kit files under `.agents/kit/`, seeds project routers and context when they do not already exist, and generates provider adapters. Project context (`.agents/context/`) and task records (`.agents/work/`) are kept separate from the reusable kit.

### Agent Roles

| Role | Responsibility |
| --- | --- |
| `orchestrator` | Triage, routing, task tracking, and approval gates |
| `product-ux` | User stories and interface specifications |
| `architect` | API contracts, schema plans, and architecture decisions |
| `backend` | Domain logic, APIs, persistence, and unit tests |
| `frontend` | UI components, client state, accessibility, and API integration |
| `qa` | Integration, E2E, and regression verification |
| `security` | Application, dependency, and configuration audits |
| `reviewer` | Diff review, context synchronization, and changelog updates |

### Execution Lanes

- **Express:** Small, isolated changes. A specialist runs `unslop` and project checks, then appends a signed entry to `.agents/work/<YYYY-MM-DD>/<agent>.md`.
- **Standard:** Features within the existing architecture. Work is tracked in `.agents/work/<YYYY-MM-DD>/<slug>/plan.md` and pauses for Human Gate 1 after the product/UX specification.
- **Full:** New domains, schema changes, external integrations, or Greenfield work. It uses both Human Gates and the full architecture, implementation, QA, security, and review pipeline.

## Prerequisites & Configuration

Git and Bash are needed to run the shell scripts. `uv` is optional and is only consulted when `install.sh --with-tools` is used to install the optional `graphifyy` tool.

The installer and update script use these source settings:

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `AGENTS_KIT_REPO` | No | `https://github.com/JeisiRosales/agents-kit.git` | Git repository used as the kit source. |
| `AGENTS_KIT_REF` | No | `main` | Branch or ref cloned by install and update scripts. |

`sync-adapters.sh` reads these optional settings from the environment and, when present, `.agents/adapters.env`:

| Variable | Required | Description |
| --- | --- | --- |
| `AGENTS_PROVIDER` | No | Provider: `antigravity`, `claude`, `deepseek`, or `opencode`. |
| `MODEL_REASONING` | No | Model ID for reasoning-tier agents. |
| `MODEL_FAST` | No | Model ID for fast-tier agents. |
| `AGENTS_OUT_DIR` | No | Override the generated agent output directory. |

Without model overrides, the generated adapters omit `model` and defer to the host tool's default.

## Local Setup & Scripts

Clone this repository, then install the kit into a project directory:

```bash
git clone https://github.com/JeisiRosales/agents-kit.git
cd agents-kit
bash scripts/install.sh --target /path/to/project --provider antigravity
```

The provider can also be selected positionally. If `--target` is omitted, the current directory is used.

| Action | Command |
| --- | --- |
| Show installer options | `bash scripts/install.sh --help` |
| Update an installed kit | `bash /path/to/project/.agents/kit/scripts/update.sh --target /path/to/project` |
| Sync provider agent files | `bash /path/to/project/.agents/kit/scripts/sync-adapters.sh --target /path/to/project --provider claude` |
| Remove the kit and preserve project context | `bash scripts/uninstall.sh --target /path/to/project` |
| Remove the kit and all project context and routers | `bash scripts/uninstall.sh --target /path/to/project --purge` |

`install.sh` also supports `--with-tools`, `--readonly-kit`, `--force`, and `--no-adapters`. `update.sh` supports `--readonly-kit` and `--no-adapters`. Review `--force` and `--purge` before using them: they overwrite or remove project files, respectively.

Check shell syntax with:

```bash
bash -n scripts/install.sh scripts/update.sh scripts/uninstall.sh scripts/sync-adapters.sh
```

## Using the Kit in a Target Project

1. **Configure models (optional):** Edit `.agents/adapters.env` to set `MODEL_REASONING` and `MODEL_FAST`, then run `sync-adapters.sh`.
2. **Initialize project context:**
   - **Existing codebase:** Run `@.agents/kit/skills/bootstrap-context/SKILL.md` in your assistant to populate `.agents/context/` from verified repository files.
   - **Greenfield project:** Start with `@orchestrator` to define the stack and domain before writing code.
3. **Execute tasks:** Route small fixes through the **Express** lane (`.agents/work/<YYYY-MM-DD>/<agent>.md`) or features through **Standard** / **Full** lanes (`.agents/work/<YYYY-MM-DD>/<slug>/plan.md`).

## Provider Adapter Output

`sync-adapters.sh` writes `antigravity`, `claude`, and `deepseek` agents to `.claude/agents/`. For `opencode`, it writes to `.opencode/agent/` and emits edit permissions for documentation-only roles.
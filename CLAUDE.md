# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

**GitHub Spec Kit** is a toolkit for Spec-Driven Development (SDD). The core deliverable is the `specify` CLI (`src/specify_cli/`) — a Python tool that bootstraps projects with templates, scripts, and AI agent integrations for the SDD workflow.

The CLI is published as the `specify-cli` PyPI package. When installed into a target project via `specify init`, it writes command files into the project's AI agent directories (e.g., `.claude/commands/`, `.gemini/commands/`), sets up shared templates and scripts under `.specify/`, and registers the spec-driven workflow commands for use in the agent of the user's choice.

## Commands

```bash
# Install dependencies and CLI from working tree
uv sync --extra test
uv pip install -e .

# Run all tests
uv run pytest

# Run a single test file
uv run pytest tests/integrations/test_integration_claude.py -v

# Run a single test
uv run pytest tests/integrations/test_integration_claude.py::TestClaudeIntegration::test_setup -v

# Run the focused agent config consistency check
uv run python -m pytest tests/test_agent_config_consistency.py -q

# Verify the CLI works
uv run specify --help

# Initialize a test project
uv run specify init <temp-dir>/test-project --integration claude
```

There is no separate lint command; linting is handled by markdownlint (see `.markdownlint-cli2.jsonc`) for Markdown files.

## Architecture

### Integration System

Every supported AI agent is a **self-contained subpackage** under `src/specify_cli/integrations/<key>/`. Each subpackage exposes exactly one class that inherits from one of four base classes in `src/specify_cli/integrations/base.py`:

| Base class | Output format | Example agents |
|---|---|---|
| `MarkdownIntegration` | `.md` files | Claude (legacy), Windsurf, Cursor, Roo |
| `TomlIntegration` | `.toml` files | Gemini, Tabnine |
| `YamlIntegration` | `.yaml` recipe files | Goose |
| `SkillsIntegration` | `speckit-<name>/SKILL.md` | Claude, Codex, Kimi, Agy |
| `IntegrationBase` (direct) | Custom | Copilot (generates `.agent.md` + `.prompt.md` + VS Code settings) |

All integrations are instantiated and added to the global `INTEGRATION_REGISTRY` in `src/specify_cli/integrations/__init__.py` by `_register_builtins()`. **The registry is the single source of truth** — `AGENT_CONFIG` and `CommandRegistrar.AGENT_CONFIGS` in `__init__.py` / `agents.py` are both derived from the registry at import time, not maintained separately.

Each integration class sets three required class attributes:
- `key` — unique ID; for CLI-based integrations (`requires_cli: True`) this must match the actual CLI executable name
- `config` — agent metadata dict (`name`, `folder`, `commands_subdir`, `install_url`, `requires_cli`)
- `registrar_config` — command output config dict (`dir`, `format`, `args`, `extension`)

And one optional attribute:
- `context_file` — path to the agent's context/instructions file (e.g., `"CLAUDE.md"`). The base class manages a `<!-- SPECKIT START -->…<!-- SPECKIT END -->` section in this file during install/uninstall.

The `setup()` method (called during `specify init` / `specify integrate add`) copies command templates from `templates/commands/` into the agent's configured directory, processing them through `process_template()` to substitute `{SCRIPT}`, `{ARGS}`, `__AGENT__`, `__CONTEXT_FILE__`, and `__SPECKIT_COMMAND_<NAME>__` placeholders.

### Template Resolution and the Preset System

Templates live in `templates/` (or the bundled `core_pack/templates/` inside the wheel). When a command runs inside an initialized project, `PresetResolver` (`src/specify_cli/presets.py`) walks a priority stack to find the right template:

1. `.specify/templates/overrides/` — project-local overrides
2. `.specify/presets/<id>/templates/` — installed presets (lowest `priority` number wins)
3. `.specify/extensions/<id>/templates/` — extension-provided templates
4. `.specify/templates/` — core defaults

The same resolution logic exists in three implementations that must stay consistent: Python (`PresetResolver.resolve_content()`), Bash (`scripts/bash/common.sh`), and PowerShell (`scripts/powershell/common.ps1`). If you change composition logic in one, update the others.

Presets support four composition strategies via a `strategy` field: `replace` (default), `prepend`, `append`, and `wrap` (where `{CORE_TEMPLATE}` in the preset is substituted with lower-priority content).

### Workflow Engine

`src/specify_cli/workflows/` implements a YAML-based workflow engine. `WorkflowDefinition.from_yaml()` loads a workflow, the `WorkflowEngine` executes steps sequentially, and `RunState` is persisted to `.specify/workflows/runs/<run_id>/state.json` after each step for resume support.

The engine dispatches each step by `type_key` through `STEP_REGISTRY` (populated in `src/specify_cli/workflows/__init__.py`). Ten built-in step types live under `src/specify_cli/workflows/steps/`: `command`, `prompt`, `shell`, `gate`, `if`, `switch`, `while`, `do-while`, `fan-out`, `fan-in`.

Expressions in workflow YAML use `{{ expr }}` Jinja2-like syntax, evaluated by `src/specify_cli/workflows/expressions.py`. The namespace provides `inputs`, `steps`, `item` (fan-out), and `fan_in`.

### Extension System

Extensions are modular packages that add commands and hooks to the workflow. Installed extension manifests live in `.specify/extensions/<id>/`. The `ExtensionRegistry` and `ExtensionError` types are in `src/specify_cli/extensions.py`.

Extension command names follow the pattern `speckit.<ext-id>.<cmd-name>` (3 dot-separated segments). The `CommandRegistrar` (`src/specify_cli/agents.py`) handles writing command files to all detected agent directories when a preset or extension is installed.

### Bundled Assets

`pyproject.toml` uses `[tool.hatch.build.targets.wheel.force-include]` to bundle `templates/`, `scripts/`, and key `extensions/`/`presets/`/`workflows/` subdirectories into the wheel under `specify_cli/core_pack/`. This lets `specify init` work without network access. Code that resolves asset paths (e.g., `shared_commands_dir()` in `IntegrationBase`) checks `core_pack/` first, then falls back to the source tree.

## Adding a New Integration

1. Create `src/specify_cli/integrations/<pkg_dir>/__init__.py` (use underscores for hyphens in the dir name). Subclass the appropriate base class and set `key`, `config`, `registrar_config`, and `context_file`.
2. Add an import and `_register(NewIntegration())` call inside `_register_builtins()` in `src/specify_cli/integrations/__init__.py` — keep both lists alphabetical.
3. Add a test file at `tests/integrations/test_integration_<key_with_underscores>.py` (see existing tests for the pattern).
4. Run `pytest tests/integrations/test_integration_<key>.py tests/test_agent_config_consistency.py -v`.

## Key Conventions

- **Template placeholders**: Command templates use `__SPECKIT_COMMAND_<NAME>__` (upper-case, underscores) for cross-command references; `process_template()` resolves these to `/speckit.<name>` (markdown) or `/speckit-<name>` (skills) at install time.
- **Manifest tracking**: Every file an integration writes is recorded in `.specify/integrations/<key>.manifest.json` with its SHA-256 hash. Uninstall only removes files whose hash still matches.
- **AI disclosure**: All AI-assisted contributions to this repo must be disclosed in the PR.
- **Manual testing required**: Any change that affects a slash command's behavior requires manual testing through an AI coding agent before the PR is accepted (see `CONTRIBUTING.md` for the testing protocol).

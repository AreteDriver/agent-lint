# agent-lint

**CLI tool for cost estimation and anti-pattern detection in agent workflow YAML configs.**
Catch expensive, fragile, or ungoverned agent workflows before they hit production.

[![PyPI](https://img.shields.io/pypi/v/agentlinter.svg)](https://pypi.org/project/agentlinter/)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://python.org)
[![License: BUSL-1.1](https://img.shields.io/badge/License-BUSL--1.1-blue.svg)](LICENSE)
[![CI](https://github.com/AreteDriver/agent-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/AreteDriver/agent-lint/actions)

---

## Try a failing check

**Status · Maintained static analyzer.** After installing the published CLI with `pip install agentlinter` in a virtual environment, save this example as `review.yaml`:

```yaml
name: No Budget Workflow
steps:
  - id: plan
    type: claude_code
    params:
      role: planner
      prompt: "Plan"
  - id: build
    type: claude_code
    params:
      role: builder
      prompt: "Build"
```

Run `agent-lint lint review.yaml --fail-under 100`. The [test fixture](tests/conftest.py) omits a token budget. The [CLI regression test](tests/test_cli.py) expects `Below threshold` and exit code 1. The check runs without executing either workflow step.

## What this demonstrates

- Translating AI workflow governance into executable, reviewable checks.
- Static analysis for cost exposure, retry behavior, schemas, secrets, and fragile coordination.
- CLI, CI, SARIF, documentation, packaging, and security practices for a focused developer tool.

## Current status and limitations

This is an active independent static analyzer. Findings are heuristics and review aids, not proof that a workflow is safe, compliant, or inexpensive at runtime. Model prices and supported workflow formats can change. See [Project Status](STATUS.md), [Security](SECURITY.md), and [Changelog](CHANGELOG.md).

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check .
```

## The Problem

Agent workflows fail in predictable ways: unbounded loops, no retry limits, missing cost guards, parallel branches with no coordination. Most teams find these problems in production — after a $400 API bill or a stuck workflow that ran for six hours.

`agent-lint` finds them at config time.

![agent-lint demo](docs/assets/agent-lint-demo.gif)

---

## Install

```bash
pip install agentlinter
```

---

## Usage

```bash
# Lint a single workflow config
agent-lint lint workflow.yaml

# Lint all workflows in a directory, fail CI if score < 80
agent-lint lint workflows/ --fail-under 80

# Estimate token/cost exposure for a workflow
agent-lint estimate workflow.yaml --provider anthropic

# Generate a full audit report
agent-lint lint workflows/ --format markdown

# Suggest autofixes as a diff patch
agent-lint lint workflow.yaml --fix
```

---

## What It Detects

**Anti-patterns:**
- Unbounded retry loops (no max_retries or timeout)
- Missing cost guards on high-token operations
- Parallel agent branches with no merge strategy
- Hard-coded API keys in config (security)
- Missing checkpointing on long-running workflows
- Agents with no defined output schema

**Cost estimation:**
- Token budget projection per workflow step
- Worst-case / expected-case / best-case cost ranges
- Model-aware pricing (Claude, GPT-5.6, and self-hosted Ollama models)

**Scoring:**
- 0-100 score per workflow
- Error (-15 pts), warning (-5 pts), info (-1 pt)
- CI integration: `--fail-under` threshold

---

## CI Integration

```yaml
- uses: actions/checkout@v4
- uses: AreteDriver/agent-lint@v0.4.0
  with:
    path: workflows/
    fail-under: 80
```

Treat your agent configs like production code. Gate them the same way.

---

## Licensing & Tiers

`agent-lint` is available in two tiers:

**Free** — Always free, no license key required:
- `lint` — anti-pattern detection
- `estimate` — token/cost estimation
- `status` — show version and tier info

**Pro** — Unlock additional features with a license key:
- `compare` — compare costs across providers side-by-side
- Markdown export for audit reports
- Custom pricing tables
- Custom rule packs
- Historical tracking and trend analysis

Activate Pro with an environment variable:
```bash
export AGENT_LINT_LICENSE=ALNT-XXXX-XXXX-XXXX
```

---

## Why Static Analysis

No LLM dependency. No API calls. No variance between runs.
Agent configs are deterministic artifacts — they should be audited deterministically.

---

## Status

- [x] Anti-pattern detection (17 rules)
- [x] Cost estimation (Claude, GPT-5.6, legacy OpenAI, and Ollama)
- [x] CI integration with threshold gating
- [x] Markdown audit reports
- [x] SARIF output for GitHub Advanced Security
- [x] GitHub PR annotation format
- [x] Autofix diff generation (`--fix`)
- [x] Docker images (multi-arch)
- [ ] Gemini pricing model
- [ ] VS Code extension

---

## Related Projects

- **[mcp-manager](https://github.com/AreteDriver/mcp-manager)** — MCP server manager with built-in audit (`pip install arete-mcp`)
- **[ai-spend](https://github.com/AreteDriver/ai-spend)** — Cost observability for the workflows agent-lint guards (`pip install ai-spend`)

*Part of the [AreteDriver](https://github.com/AreteDriver) AI tooling ecosystem.*

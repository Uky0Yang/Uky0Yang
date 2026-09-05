# Hi, I'm Ukyo.

I build local-first security and workflow tools for AI coding agents.

My open-source work focuses on a practical question: **how can developers let coding agents work with repositories without giving up safety, clarity, or maintainability?**

## Featured: Measure the workflow, not the hype

**[repo-agent-bench](https://github.com/Uky0Yang/repo-agent-bench)** runs the same coding task across vanilla agents, `AGENTS.md`, Agent Skills, MCP setups, or custom commands in disposable git worktrees. Deterministic checks—not agent claims—decide the result, with reviewable pass-rate, time, churn, token, and diff evidence.

```bash
git clone https://github.com/Uky0Yang/repo-agent-bench.git
cd repo-agent-bench
python -m pip install -e .
repo-agent-bench run examples/demo/benchmark.yml --output .repo-agent-bench/demo
```

Open `.repo-agent-bench/demo/summary.html` to inspect the report. The bundled demo uses a deterministic fake agent and requires no API key. Its vanilla trials intentionally fail, so exit code `1` is expected after the reports are written.

## Start Here

| Project | Use it when you need to | Try it |
| --- | --- | --- |
| **[repo-agent-bench](https://github.com/Uky0Yang/repo-agent-bench)** | Compare coding-agent workflows on your own repository with isolated trials and deterministic checks | `pip install git+https://github.com/Uky0Yang/repo-agent-bench.git` |
| **[repo-trust-scan](https://github.com/Uky0Yang/repo-trust-scan)** | Inspect an unfamiliar repository before opening it with Codex, Claude Code, Cursor, or Copilot | `uvx repo-trust-scan scan ./repo` |
| **[mcp-server-doctor](https://github.com/Uky0Yang/mcp-server-doctor)** | Diagnose MCP client configuration, process startup, and stdio handshake failures | `uvx mcp-server-doctor check ./mcp.json` |
| **[agent-rules-lint](https://github.com/Uky0Yang/agent-rules-lint)** | Check AGENTS.md, CLAUDE.md, Cursor rules, and Copilot instructions for quality and safety issues | `uvx agent-rules-lint ./repo` |

[![repo-trust-scan on PyPI](https://img.shields.io/pypi/v/repo-trust-scan?label=repo-trust-scan)](https://pypi.org/project/repo-trust-scan/)
[![mcp-server-doctor on PyPI](https://img.shields.io/pypi/v/mcp-server-doctor?label=mcp-server-doctor)](https://pypi.org/project/mcp-server-doctor/)
[![agent-rules-lint on PyPI](https://img.shields.io/pypi/v/agent-rules-lint?label=agent-rules-lint)](https://pypi.org/project/agent-rules-lint/)

All three core tools are dependency-free, safe for local and CI use, and published through PyPI Trusted Publishing.

## Agent OSS Toolkit

The wider toolkit covers the repository lifecycle from creation to maintenance:

| Stage | Project | What it does |
| --- | --- | --- |
| Create | [agent-repo-kit](https://github.com/Uky0Yang/agent-repo-kit) | Scaffold launch-ready, agent-friendly open-source repositories. |
| Understand | [repo-context-card](https://github.com/Uky0Yang/repo-context-card) | Generate compact repository context cards for coding agents. |
| Measure workflows | [repo-agent-bench](https://github.com/Uky0Yang/repo-agent-bench) | A/B test agent instructions, Skills, MCP setups, and commands with deterministic evidence. |
| Validate instructions | [agent-rules-lint](https://github.com/Uky0Yang/agent-rules-lint) | Lint repository-level agent instructions before they affect real work. |
| Check trust | [repo-trust-scan](https://github.com/Uky0Yang/repo-trust-scan) | Detect risky execution surfaces, hooks, MCP configs, and trust-boundary issues. |
| Diagnose MCP | [mcp-server-doctor](https://github.com/Uky0Yang/mcp-server-doctor) | Diagnose client configuration and stdio handshake failures for MCP servers. |
| Validate MCP Apps | [mcp-app-check](https://github.com/Uky0Yang/mcp-app-check) | Statically check MCP Apps readiness and common security issues without running target code. |
| Prepare release | [oss-launch-check](https://github.com/Uky0Yang/oss-launch-check) | Audit open-source launch readiness across documentation, legal, CI, security, and packaging. |

## Other Projects

- [consulting-skills-lab](https://github.com/Uky0Yang/consulting-skills-lab) — production-ready Codex consulting skills with examples, evaluations, and release packages.
- [awesome-ai-agents-zh](https://github.com/Uky0Yang/awesome-ai-agents-zh) — a curated Chinese directory of AI agents, MCP tools, and AI developer tooling.

## Design Principles

- Local-first and privacy-conscious
- No model or network calls in default analysis paths
- Deterministic output that works in CI
- Clear findings with practical remediation
- Useful to humans before it is clever for agents

Based in London. Building in public, improving the toolkit through real repository use, and open to thoughtful issues and contributions.

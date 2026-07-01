# Hi, I build small tools for AI coding agents and open-source maintainers.

I am working on a practical toolkit for launching, auditing, and maintaining agent-ready open-source repositories.

## Agent OSS Toolkit

| Project | What it does |
| --- | --- |
| [agent-repo-kit](https://github.com/Uky0Yang/agent-repo-kit) | Scaffold launch-ready, AI-agent-friendly repositories with README, AGENTS.md, CI, tests, security/community files, and templates. |
| [oss-launch-check](https://github.com/Uky0Yang/oss-launch-check) | Audit whether a repository is ready to launch as open source across docs, CI, tests, license, security, and community basics. |
| [repo-context-card](https://github.com/Uky0Yang/repo-context-card) | Generate compact repository context cards so AI coding agents can understand a project faster. |
| [agent-rules-lint](https://github.com/Uky0Yang/agent-rules-lint) | Lint AGENTS.md, CLAUDE.md, Cursor rules, and Copilot instructions before they confuse your coding agent. |
| [awesome-ai-agents-zh](https://github.com/Uky0Yang/awesome-ai-agents-zh) | Chinese directory for AI Agents, MCP, AI DevTools, and production practices. |

## Start Here

If you are creating a new project:

```bash
agent-repo-kit create my-tool --template python-cli
oss-launch-check my-tool
repo-context-card my-tool --output my-tool/CONTEXT_CARD.md
agent-rules-lint my-tool
```

## Principles

- Standard-library-first tools
- No default network calls
- No default model calls
- CI-friendly output
- Useful for humans and AI coding agents

I am actively improving these projects with more templates, checks, and release workflows.

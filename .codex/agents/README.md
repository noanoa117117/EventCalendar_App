# Project subagents

Codex loads the agent definitions in this directory when spawning subagents. See [AGENTS.md](../../AGENTS.md) for delegation and verification rules.

- `auditor` reviews read-only and reports findings with file references and severity.
- `coder` implements a bounded change and reports changed files and validation. It requests `gpt-5.6-luna`. If unavailable, select an available model or update `coder.toml`.

# Scholion

*σχόλιον (scholion): a note written in the margin of a manuscript. Scholion keeps notes in the margins of your code.*

**Context-first version control for coding agents.** Each task runs in its own isolated [jj](https://github.com/jj-vcs/jj) workspace. Decisions and dead ends are recorded next to the code they concern. Any agent that picks the work up gets a deterministic, token-budgeted **context pack** instead of re-reading the repository.

- **One memory for every agent**: Claude Code, Codex, Grok Build, Gemini CLI, Cursor Agent, or any MCP client.
- **One backlog**: post work with tags; each agent takes what fits it, another agent reviews it, and the reviewer merges what it approves.
- **No LLM inside**: packs and routing are deterministic rules.
- **Free and open source** ([MIT](https://github.com/vinhqbui/scholion/blob/main/LICENSE)), no seat caps.

> Scholion is vibe-coded: AI coding agents wrote almost all of it, with one human steering and reviewing. Treat it as an experiment, not audited infrastructure. See [How this was built](https://github.com/vinhqbui/scholion/blob/main/README.md#how-this-was-built).

## Quick start

```bash
curl -fsSL https://raw.githubusercontent.com/vinhqbui/scholion/main/scripts/install.sh | sh
cd your-repo && av init                                   # daemon up, repo added, Claude Code wired
av init --for codex --for gemini --for grok --for cursor  # same MCP server for other agents
```

Then open the dashboard at <http://localhost:7420/ui>. More in [[Getting Started]].

## Wiki pages

| Page | What it covers |
|---|---|
| [[Getting Started]] | Install, lite mode, the Docker stack, first task |
| [[Concepts]] | Tasks, records, anchors, conventions, context packs, the task lifecycle |
| [[CLI Reference]] | The `scholion` / `av` commands you use day to day |
| [[Agent Integrations]] | MCP server and tools, Claude Code hooks, Codex, Grok, Gemini, Cursor, others |
| [[Multi-Agent Routing]] | Agent profiles, the backlog, `av next`, the review loop, `av watch` |
| [[Post-Merge Checks]] | Runner, health, bisect, revert, `why` |
| [[Architecture]] | Crates, where state lives, main paths, concurrency, failure behaviour |
| [[Configuration]] | Environment variables |
| [[Security]] | Auth token, trust model, reporting issues |
| [[Benchmarks]] | What has been measured, and what has not |
| [[Contributing]] | Building, testing, invariants |

## Links

- Source: <https://github.com/vinhqbui/scholion>
- Releases: <https://github.com/vinhqbui/scholion/releases>
- Changelog: [CHANGELOG.md](https://github.com/vinhqbui/scholion/blob/main/CHANGELOG.md)
- Recorded demo run: <https://openevaluations.si/demo>

*Scholion is an independent project. It borrows ideas from Anthropic's public article [Redesigning source control](https://www.anthropic.com/research/redesigning-source-control) but is not affiliated with, endorsed by or derived from code by Anthropic.*

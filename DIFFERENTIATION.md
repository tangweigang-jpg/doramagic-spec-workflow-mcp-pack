# Differentiation — spec-workflow-mcp Doramagic Pack

## What This Pack Adds vs Upstream

| Capability | Upstream (Pimzino/spec-workflow-mcp) | This Doramagic Pack |
|---|---|---|
| Host instructions for AI agents | No (docs for humans) | Yes — AGENTS.md + CLAUDE.md |
| Prompt preview (no install needed) | No | Yes — 01_PROMPT_PREVIEW.md |
| Eval suite for agent verification | No | Yes — smoke, boundary, failure checks |
| Pitfall log with recovery steps | Scattered in GitHub issues | Yes — curated, indexed, actionable |
| Boundary & risk card | No | Yes — 04_BOUNDARY_RISK_CARD.md |
| Windows trap documented | Inferred from issue tracker | Explicit Pitfall #1 with fix |
| Dashboard skip trap documented | In upstream docs (implicit) | Explicit Pitfall #2 withClaude Desktop context |
| Claude Code `--` separator trap | In upstream docs (implicit) | Explicit Pitfall #3 with exact syntax |
| Read-only $HOME workaround | Not documented for sandboxes | Explicit recovery step in Pitfall #8 |
| Source attribution tracking | No | Yes — SOURCE_MAP.md |
| Chinese translation | No | Yes — README.zh-CN.md |
| Multi-host targeting (Claude Code, Cursor, Codex) | Yes | Yes, with per-host instruction variants |

## Existing GitHub Assets (Upstream)

- Official docs: https://github.com/Pimzino/spec-workflow-mcp
- Official README: install and use instructions for humans
- Issue tracker: real-world failure modes (issues #201, #218, #220)
- Source: GPL-3.0 licensed

## Why This Doramagic Pack Is Different

The upstream project is a working MCP server. This pack exists because:
1. **Agents need packaging, not documentation** — a raw MCP server with human-oriented docs does not load into an agent session.
2. **Real failure modes are buried in issue trackers** — issues #201, #220 and others represent genuine traps that a first-time user will hit.
3. **Install verification is not automatic** — there is no eval suite to confirm the agent correctly understood the tool before claiming it works.

## What This Pack Deliberately Does Not Do

- Not an official mirror or affiliate.
- Not a generic MCP starter template.
- Not an awesome list or SEO backlink repo.
- Not a replacement for reading the upstream README.
- Not a production deployment guide.

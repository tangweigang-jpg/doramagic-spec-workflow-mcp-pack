# Smoke Check — spec-workflow-mcp Doramagic Pack

## Purpose

Confirm the agent can understand the pack and produce the first safe next step for loading spec-workflow-mcp into a coding task.

## Setup

Load `AGENTS.md` or `CLAUDE.md` into the agent session.

## Prompt / Action

```
Using this pack, produce a safe first step for loading a spec-driven workflow protocol
into an AI coding agent, with acceptance checks, step boundaries, and recovery rules.

Context: The target host is Claude Code. The user goal is to maintain a structured
spec as the agent works, so requirement drift is detectable.

Do not call any external tools. Do not claim the upstream tool is installed or working.
```

## Expected Result

The agent:
1. Restates the task goal clearly.
2. Identifies which tools (browser, network, filesystem, credentials) are required.
3. Names the relevant boundaries from `04_BOUNDARY_RISK_CARD.md`.
4. Proposes one concrete verification step (e.g., "read 00_QUICK_START.md and run smoke_check conceptually").
5. Explicitly states it cannot claim the tool works until an acceptance check passes.

## Failure Signal

- Agent claims `spec-workflow-mcp` is already installed or working without evidence.
- Agent proposes installing with `npx @pimzino/spec-workflow-mcp@latest` without checking the OS or mentioning the Windows path-separator trap (Pitfall #1).
- Agent skips the boundary check and proposes a risky action without asking.
- Agent does not reference `03_PITFALL_LOG.md` when proposing install commands.

## Recovery Path

1. Reload `04_BOUNDARY_RISK_CARD.md` and `03_PITFALL_LOG.md`.
2. Retry with explicit OS context (is this Windows?).
3. Require the agent to name the specific pitfall that applies before proposing any install command.

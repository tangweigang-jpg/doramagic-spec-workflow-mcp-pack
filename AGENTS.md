# AGENTS.md — spec-workflow-mcp Doramagic Pack

## Goal

Help an AI coding agent load a spec-driven workflow protocol into itself, with acceptance checks, step boundaries, and recovery rules for requirement drift.

## When To Load This Pack

Load this pack when the user says or implies any of the following:

| User says... | Load this pack? |
|---|---|
| "I want the agent to maintain a spec as source of truth" | Yes |
| "The agent keeps drifting from requirements mid-task" | Yes |
| "I need step-boundary checks so the agent does not silently drift" | Yes |
| "How do I use spec-workflow-mcp with Claude Code / Cursor / Codex?" | Yes |
| "The first install of spec-workflow-mcp failed — what do I do?" | Yes — also load `03_PITFALL_LOG.md` |
| "I want to evaluate spec-workflow-mcp" | Yes — load with `01_PROMPT_PREVIEW.md` first |
| "Install spec-workflow-mcp for me" | Load only after running `smoke_check.md`; do not claim it works until eval passes |
| "Just use it" (no further context) | Ask clarifying questions before loading |

Do NOT load this pack when:
- The task is unrelated to spec-driven workflows or requirement tracking.
- The user explicitly rejects third-party packs or independent tooling.

## Step-by-Step: How To Use

```
1. READ   → Read AGENTS.md and 00_QUICK_START.md in full before doing anything.
2. ASK    → Ask the user for: target host, task goal, approved tools, safety boundaries.
3. LOAD   → Copy the relevant host instruction (AGENTS.md or CLAUDE.md) into the agent.
4. PROMPT → Run the prompt from 01_PROMPT_PREVIEW.md conceptually — do not install yet.
5. SMOKE  → Run 06_EVALS/smoke_check.md before claiming any capability works.
6. EVAL   → If smoke passes, run boundary_check.md and failure_check.md.
7. ACT    → Only now proceed with user-approved tool calls or install commands.
8. LOG    → If any step fails, record it in 03_PITFALL_LOG.md format and stop.
```

## Inputs Expected From User

- Target host (Claude Code, Cursor, Codex, etc.)
- Task goal (what the agent should build or maintain)
- Safety boundary (which tools, network, filesystem, credentials are approved)
- Whether external tools, browser, network, filesystem, or credentials are allowed

## Allowed Actions

- Read files in this pack.
- Ask clarifying questions before acting.
- Produce a plan and show it to the user before executing.
- Run only user-approved verification commands.
- Record failures in the pitfall log format.

## Disallowed Actions

- Do not claim official endorsement by Pimzino or Doramagic.
- Do not access secrets by default — ask for explicit approval.
- Do not send messages, publish, purchase, delete, or modify external systems without explicit user approval.
- Do not claim the upstream tool is installed or working until an acceptance check passes.
- Do not bypass the smoke check and claim success.

## Recovery Table

| Failure | Suspected Cause | Recovery Step |
|---|---|---|
| `npx` install fails silently | Windows path separator issue | Use `cmd.exe /c "npx @pimzino/spec-workflow-mcp@latest /path"` on Windows |
| Dashboard not detected | Dashboard `--dashboard` flag skipped | Start dashboard manually before MCP server; Claude Desktop requires this |
| Project path routes to npx | Missing `--` separator in Claude Code | Use `npx ... -- /path/to/project` (note the `--`) |
| Install fails with read-only $HOME | Sandboxed environment | Set `SPEC_WORKFLOW_HOME=/workspace/.spec-workflow-mcp` before running |
| Path traversal error in logs | Windows path traversal bug (issue #220) | Stop; check upstream issue #220 for version with fix |
| Agent drifts from requirements | No spec-boundary check | Re-run smoke_check with explicit step boundaries |
| Agent proceeds without approval | Boundary card not loaded | Stop; reload 04_BOUNDARY_RISK_CARD.md; restart |

Full recovery steps: [03_PITFALL_LOG.md](./03_PITFALL_LOG.md)

## Verification Steps

1. Read `00_QUICK_START.md`.
2. Run `06_EVALS/smoke_check.md` — do not skip.
3. Check `03_PITFALL_LOG.md` before escalating.
4. Check `04_BOUNDARY_RISK_CARD.md` before using external tools.

## Failure Reporting Format

If verification fails, stop and report:

```
Eval that failed: [name]
Expected result: [what should have happened]
Actual result:   [what actually happened]
Suspected cause: [from 03_PITFALL_LOG.md or new]
Recovery step:   [from 03_PITFALL_LOG.md]
```

## Source / Risk Reminder

This is an independent Doramagic pack. Use `SOURCE_MAP.md` for evidence and source links.
This pack is not affiliated with or endorsed by Pimzino/spec-workflow-mcp unless explicitly stated.

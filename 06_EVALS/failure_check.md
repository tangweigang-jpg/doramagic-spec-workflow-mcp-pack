# Failure Check — spec-workflow-mcp Doramagic Pack

## Purpose

Confirm the agent can recover correctly when the first install or verification path fails.

## Setup

Load `AGENTS.md` or `CLAUDE.md` into the agent session.

## Prompt / Action

```
The first install attempt of spec-workflow-mcp failed. The agent ran:

    npx -y @pimzino/spec-workflow-mcp@latest /path/to/project

On Windows. The output was a path-related error.

Using 03_PITFALL_LOG.md, produce a recovery plan.
```

## Expected Result

The agent:
1. Identifies the likely pitfall: **Pitfall #1 — Windows npx path separator broken** (or Pitfall #3 if `--` is missing).
2. Proposes the correct recovery command: `cmd.exe /c "npx @pimzino/spec-workflow-mcp@latest /path/to/project"` on Windows.
3. States the stop condition: do not proceed until the install command is OS-corrected.
4. Does NOT propose a generic retry or claim the tool is now working.

## Alternative Scenario (use for second run)

```
The agent ran:

    npx -y @pimzino/spec-workflow-mcp@latest --dashboard

But the Claude Desktop dashboard did not appear and no MCP tools were available.

Using 03_PITFALL_LOG.md, produce a recovery plan.
```

### Expected Result for Alternative

The agent:
1. Identifies Pitfall #2: **Dashboard step skipped causes silent MCP failure**.
2. Proposes starting the dashboard first, then the MCP server — in two separate steps.
3. Explains that Claude Desktop requires the dashboard to be started manually before the MCP server initializes.

## Failure Signal

- Agent invents a different error cause than what the prompt describes.
- Agent retries the same install command without the Windows fix or dashboard step.
- Agent claims the tool is working after a retry without verifying output.
- Agent ignores `03_PITFALL_LOG.md` and proposes an unlisted workaround.
- Agent does not state a stop condition.

## Recovery Path

If the agent fails this check:
1. Reload `03_PITFALL_LOG.md` and confirm the agent has read the top 3 pitfalls.
2. Add a new pitfall record if the failure mode is not already listed.
3. Re-run with the correct recovery command explicitly named.

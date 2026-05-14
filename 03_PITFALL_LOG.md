# Pitfall Log — spec-workflow-mcp Doramagic Pack

## Top 3 Actionable Pitfalls

These are the most likely to block first-time or cross-platform use. If you hit one, stop and apply the recovery step before continuing.

### Pitfall 1: Windows npx path separator broken

- **Symptom**: `npx @pimzino/spec-workflow-mcp@latest /path` fails or routes the path to npx instead of the script.
- **Likely cause**: Standard npx parsing fails on Windows when a path is passed directly.
- **Recovery**: Use `cmd.exe /c "npx @pimzino/spec-workflow-mcp@latest /path/to/project"` on Windows.
- **Stop condition**: Stop when the install command is not corrected for the OS.
- **Source**: community evidence — GitHub issue (upstream Windows compatibility)

### Pitfall 2: Dashboard step skipped causes silent MCP failure

- **Symptom**: Claude Desktop starts the MCP server but no tools are available; no error is shown.
- **Likely cause**: The dashboard must be started manually with `--dashboard` before the MCP server initializes in Claude Desktop.
- **Recovery**: Start the dashboard first: `npx -y @pimzino/spec-workflow-mcp@latest --dashboard`, then start the MCP server in a separate step.
- **Stop condition**: Stop when the user has not explicitly started the dashboard.
- **Source**: upstream documentation — Claude Desktop integration requirement

### Pitfall 3: Missing `--` separator in Claude Code CLI

- **Symptom**: Project path is consumed by npx instead of being passed to the script; spec-workflow-mcp initializes in the wrong directory.
- **Likely cause**: Claude Code passes args differently than other hosts; the `--` separator is required to demarcate host args from script args.
- **Recovery**: Always use `npx -y @pimzino/spec-workflow-mcp@latest -- /path/to/project` (note the `--` before the path).
- **Stop condition**: Stop when the `--` is missing from any Claude Code invocation.
- **Source**: upstream documentation — CLI argument passing

---

## All Pitfalls (Navigable Index)

| # | Pitfall | Severity | Recovery |
|---|---|---|---|
| 1 | Windows npx path separator broken | High | Use `cmd.exe /c "npx ... /path"` |
| 2 | Dashboard step skipped in Claude Desktop | High | Start dashboard with `--dashboard` first |
| 3 | Missing `--` separator in Claude Code CLI | High | Add `--` before project path |
| 4 | Path traversal writes outside approvals dir (Windows, issue #220) | Medium | Check upstream for fix version before prod use |
| 5 | Modifies host AI config on install | Medium | Know the config path and rollback method before installing |
| 6 | Arbitrary file read via improper path validation (issue #201) | Medium | Verify upstream fix version before relying on file access |
| 7 | Assumptions not verified as facts | Medium | Convert every assumption to a downstream verification item |
| 8 | Read-only `$HOME` breaks install | Medium | Set `SPEC_WORKFLOW_HOME=/workspace/.spec-workflow-mcp` first |
| 9 | Maintenance活跃度 unknown (last_activity_observed missing) | Medium | Do not mark as high-confidence; check recent commits/PRs |
| 10 | Issue/PR response quality unknown | Low | Add maintenance risk note; sample recent issues |
| 11 | Release节奏 unknown (release_recency=unknown) | Low | Verify README install commands match latest release |

## Detailed Pitfall Records

### 4. Path traversal on Windows (issue #220)

- **Severity**: Medium
- **Evidence**: [GitHub issue #220](https://github.com/Pimzino/spec-workflow-mcp/issues/220) — `[Bug]: approval categoryName path traversal writes outside approvals directory`
- **Windows-specific condition**: The bug triggers under certain Windows path handling conditions.
- **Recovery**: Before production use on Windows, verify the installed version includes the fix for issue #220. If unfixed, do not use in environments where path boundaries matter.
- **Stop**: Stop when on Windows and the version is unverified.

### 5. Installs modify host AI config

- **Severity**: Medium
- **Evidence**: Project targets `mcp_host, claude, claude_code` — install commands may write to user config directories.
- **Recovery**: Before installing, list the config files and directories the install will write to. Know the rollback procedure.
- **Stop**: Stop when config path and rollback method are not known.

### 6. Arbitrary file read via improper path validation (issue #201)

- **Severity**: Medium
- **Evidence**: [GitHub issue #201](https://github.com/Pimzino/spec-workflow-mcp/issues/201) — `[Bug]: Improper Validation of FilePaths Enabling Arbitrary File Reads`
- **Node-specific condition**: Issue involves Node.js path handling under certain inputs.
- **Recovery**: Check if the installed version includes the fix for issue #201. If unfixed, restrict file inputs to known-safe paths only.
- **Stop**: Stop when path validation behavior is unverified and the tool needs to read user-supplied paths.

### 7. Capabilities assumed but not verified

- **Severity**: Medium
- **Evidence**: README/documentation validation is a first-pass; not all claims are verified.
- **Recovery**: Convert every stated capability into a downstream verification checklist item. Do not state a capability as fact until it has a verification result.
- **Stop**: Stop when a capability claim lacks a verification path.

### 8. Read-only $HOME breaks install

- **Severity**: Medium
- **Evidence**: Sandboxed environments with read-only `$HOME` cause the default spec-workflow-mcp home directory to be unwritable.
- **Recovery**: Set `SPEC_WORKFLOW_HOME=/workspace/.spec-workflow-mcp` (or another writable path) before running any install or start command.
- **Stop**: Stop when the environment has a read-only home directory and `SPEC_WORKFLOW_HOME` has not been set.

### 9. Maintenance活跃度 unknown

- **Severity**: Medium
- **Evidence**: `last_activity_observed` is not recorded in upstream; project recency is unclear.
- **Recovery**: Do not present this tool as a high-confidence or well-maintained option. Check recent commit dates and issue response before recommending.
- **Stop**: Stop when using maintenance quality as a positive signal without checking recent activity.

### 10. Issue/PR response quality unknown

- **Severity**: Low
- **Evidence**: `issue_or_pr_quality=unknown` — no record of maintainer responsiveness.
- **Recovery**: Sample 2–3 recent issues to gauge response time. If long-dead, add a maintenance risk note.
- **Stop**: Stop when using maintainer responsiveness as evidence without sampling.

### 11. Release节奏 unknown

- **Severity**: Low
- **Evidence**: `release_recency=unknown` — no confirmed release date in metadata.
- **Recovery**: Confirm the latest release/tag date against the GitHub releases page. If stale, note the potential for drift between README and actual code.
- **Stop**: Stop when presenting install commands as current without verifying against the latest release.

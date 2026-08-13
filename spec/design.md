# GitHub CLI Power — Design Specification

## Intent

Design a Kiro Power that enables agentic GitHub operations using the `gh` CLI directly, without requiring an MCP server. The power provides structured knowledge and command patterns so the agent can execute GitHub workflows via terminal commands.

## Design Decisions

### Why `gh` CLI over MCP server

| Concern | MCP Server Approach | gh CLI Approach |
|---------|--------------------|-----------------| 
| Dependencies | Requires running MCP server process (uvx, npm, etc.) | Only requires `gh` binary (single install) |
| Authentication | Token management in mcp.json config | Handled by `gh auth login` (device flow, SSH, token) |
| Latency | JSON-RPC round-trip per tool call | Direct shell execution |
| Coverage | Limited to what the MCP server exposes | Full `gh` CLI + `gh api` escape hatch for any GitHub API |
| Debugging | Opaque — errors in server logs | Transparent — stderr visible in terminal |
| Offline dev | Server must be running | Commands fail gracefully with clear errors |

### Architecture

The power is structured as a **knowledge-only power** — it contains no MCP servers, no running processes, and no custom tooling. Instead, it teaches the agent:

1. Which `gh` commands to use for each operation
2. How to format output for agentic consumption (`--json`, `--jq`)
3. How to avoid interactive prompts (explicit flags)
4. How to compose commands into multi-step workflows

### Structure

```
github-cli-power/
├── plugin.json                     # Power manifest (Agent Plugins spec)
├── power.md                        # Entry point: overview, routing, prerequisites
├── dev.kiro/
│   └── steering/
│       └── gh-cli-patterns.md      # Cross-cutting CLI conventions
├── skills/
│   ├── issues/SKILL.md             # Issue management
│   ├── pull-requests/SKILL.md      # PR lifecycle
│   ├── repos/SKILL.md             # Repository management
│   ├── releases/SKILL.md          # Release management
│   └── actions/SKILL.md           # GitHub Actions workflows
├── spec/
│   └── design.md                  # This file
├── CHANGELOG.md
└── README.md
```

## Skill Breakdown

### Issues (`skills/issues/`)
- **Scope**: CRUD for issues, search, triage, bulk operations
- **Key patterns**: `gh issue list/view/create/edit/close`, `--search` with GitHub query syntax
- **Workflows**: Triage, bug reporting, bulk close stale issues

### Pull Requests (`skills/pull-requests/`)
- **Scope**: Full PR lifecycle from creation through merge
- **Key patterns**: `gh pr create/review/merge/checks`, auto-merge, draft management
- **Workflows**: Feature branch, code review, stacked PRs, draft-to-ready

### Repos (`skills/repos/`)
- **Scope**: Repository creation, configuration, collaboration, secrets
- **Key patterns**: `gh repo create/edit/fork/sync`, `gh secret set`, `gh api` for branch protection
- **Workflows**: New project setup, fork & contribute, settings audit

### Releases (`skills/releases/`)
- **Scope**: Release creation, asset management, versioning strategies
- **Key patterns**: `gh release create/edit/upload/download`, `--generate-notes`, draft/prerelease
- **Workflows**: Standard release, build artifacts, hotfix backport, pre-release promotion

### Actions (`skills/actions/`)
- **Scope**: Workflow runs, triggers, debugging, artifacts, caches
- **Key patterns**: `gh run list/view/watch/rerun`, `gh workflow run`, `--log-failed`
- **Workflows**: CI status check, debug failures, deployment trigger, wait-for-CI-then-merge

## Steering File

### `gh-cli-patterns.md`
Cross-cutting patterns applied to all skills:
- Always use `--json` + `--jq` for structured output
- Always pass explicit flags (no interactive prompts)
- Use `-R owner/repo` for explicit repo targeting
- Use `gh api` as escape hatch for unsupported operations
- Environment variables (`GH_TOKEN`, `GH_REPO`, `GH_PAGER=""`)
- Error handling and rate limit awareness

## Prerequisites

- `gh` CLI installed and on PATH
- Authenticated via `gh auth login`
- For advanced operations: additional token scopes (`delete_repo`, `workflow`, `admin:org`)

## Non-Goals

- No custom MCP server implementation
- No GitHub App / OAuth app registration
- No web UI automation (use nova-act power for that)
- No GitHub Enterprise Server-specific handling (though `GH_HOST` is documented)

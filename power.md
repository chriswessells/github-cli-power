# GitHub CLI Power

A Kiro Power for managing GitHub repositories, issues, pull requests, releases, and Actions workflows using the `gh` CLI — no MCP server required.

## Overview

This power wraps the [GitHub CLI (`gh`)](https://cli.github.com/) to provide structured workflows for common GitHub operations directly from your terminal. It uses shell commands rather than an MCP server, making it lightweight and easy to set up.

## Prerequisites

1. **Install the GitHub CLI**: https://cli.github.com/
2. **Authenticate**: `gh auth login`
3. **Verify**: `gh auth status`

## Available Skills

| Skill | What It Covers |
|-------|---------------|
| `issues` | Create, list, search, comment on, close, and triage issues |
| `pull-requests` | Create, review, merge, and manage pull requests |
| `repos` | Clone, fork, create, configure, and manage repositories |
| `releases` | Create, edit, delete releases and manage release assets |
| `actions` | View, trigger, and manage GitHub Actions workflow runs |

## Available Steering Files

| File | What It Covers |
|------|---------------|
| `dev.kiro/steering/gh-cli-patterns.md` | General `gh` CLI conventions, output formatting, error handling, and scripting patterns |

## Routing Guide

| User wants to... | Route to |
|-------------------|----------|
| File a bug or feature request | `skills/issues` |
| Search or triage issues | `skills/issues` |
| Open a PR for current branch | `skills/pull-requests` |
| Review or merge a PR | `skills/pull-requests` |
| Create a new repo or fork | `skills/repos` |
| Configure repo settings | `skills/repos` |
| Cut a new release | `skills/releases` |
| Check CI status or re-run a job | `skills/actions` |
| Trigger a workflow dispatch | `skills/actions` |

## Key Principles

1. **Always use `--json` for structured output** — parse JSON fields rather than scraping human-readable tables.
2. **Use `--jq` for server-side filtering** — reduce output before it hits your context window.
3. **Prefer non-interactive flags** — always pass required arguments explicitly (`--title`, `--body`, `--base`, etc.) rather than relying on interactive prompts.
4. **Respect rate limits** — batch operations where possible; avoid tight loops of API calls.
5. **Check auth scope** — some operations (e.g., deleting repos, managing org settings) require elevated token scopes.

## Quick Reference

```bash
# Auth
gh auth status
gh auth login --web

# Context
gh repo view --json nameWithOwner,defaultBranchRef
gh api user --jq '.login'

# Common patterns
gh issue list --state open --limit 20 --json number,title,labels
gh pr list --state open --json number,title,headRefName,reviewDecision
gh run list --limit 5 --json status,conclusion,name,databaseId
gh release list --limit 5
```

## Troubleshooting

### Authentication Issues

**Problem**: `gh: not logged in`
**Solution**: Run `gh auth login` and follow the prompts. For CI, set `GH_TOKEN` environment variable.

**Problem**: `HTTP 403 - insufficient scope`
**Solution**: Re-authenticate with additional scopes: `gh auth refresh -s <scope>`. Common scopes: `delete_repo`, `admin:org`, `workflow`.

### CLI Not Found

**Problem**: `command not found: gh`
**Solution**: Install via your package manager:
- macOS: `brew install gh`
- Ubuntu/Debian: See https://github.com/cli/cli/blob/trunk/docs/install_linux.md
- Windows: `winget install GitHub.cli`

### Wrong Repository Context

**Problem**: Commands target the wrong repo
**Solution**: Either `cd` into the correct repo, or use `-R owner/repo` flag to specify explicitly.

---

This power uses the GitHub CLI which is licensed under the MIT license.

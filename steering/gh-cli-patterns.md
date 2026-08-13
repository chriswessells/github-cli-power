# GitHub CLI Patterns & Conventions

General patterns for using the `gh` CLI effectively in agentic workflows.

## Output Formatting

### Always use `--json` for structured output

Never parse human-readable table output. Always request JSON and extract what you need:

```bash
# GOOD - structured, predictable
gh issue list --json number,title,state,labels --limit 20

# BAD - fragile, depends on terminal width
gh issue list
```

### Use `--jq` for server-side filtering

Reduce output before it enters context. The `--jq` flag applies a jq expression server-side:

```bash
# Get just open PR numbers and titles
gh pr list --json number,title --jq '.[] | "\(.number): \(.title)"'

# Filter issues by label
gh issue list --json number,title,labels --jq '[.[] | select(.labels | any(.name == "bug"))]'

# Get a single field
gh pr view 42 --json mergeable --jq '.mergeable'
```

### Use `--template` for custom formatting

For Go template-based output:

```bash
gh issue list --json number,title --template '{{range .}}#{{.number}} {{.title}}{{"\n"}}{{end}}'
```

## Non-Interactive Usage

**Critical**: Always pass arguments explicitly. Never rely on interactive prompts.

```bash
# GOOD - fully explicit
gh issue create --title "Bug: login fails" --body "Steps to reproduce..." --label bug

# BAD - will prompt interactively (blocks agent)
gh issue create
```

### Common non-interactive flags

| Command | Required flags for non-interactive use |
|---------|---------------------------------------|
| `gh issue create` | `--title`, `--body` |
| `gh pr create` | `--title`, `--body`, `--base` (if not default) |
| `gh pr merge` | `--merge` or `--squash` or `--rebase` |
| `gh pr review` | `--approve` or `--request-changes` or `--comment`, plus `--body` |
| `gh release create` | tag name, `--title`, `--notes` or `--generate-notes` |
| `gh repo create` | repo name, `--public` or `--private` |

## Repository Context

### Implicit context (current directory)

Most commands infer the repo from the git remote in the current directory:

```bash
cd /path/to/my-repo
gh issue list  # targets my-repo
```

### Explicit context (`-R` flag)

Override with `-R owner/repo`:

```bash
gh issue list -R cli/cli
gh pr view 123 -R facebook/react
```

### Discovering current context

```bash
gh repo view --json nameWithOwner --jq '.nameWithOwner'
```

## The `gh api` Escape Hatch

For operations not covered by built-in commands, use `gh api` directly:

```bash
# GET request
gh api repos/owner/repo/contributors --jq '.[].login'

# POST request
gh api repos/owner/repo/issues/42/comments -f body="Automated comment"

# With pagination
gh api repos/owner/repo/issues --paginate --jq '.[].number'

# GraphQL
gh api graphql -f query='
  query {
    repository(owner: "owner", name: "repo") {
      issues(first: 10, states: OPEN) {
        nodes { number title }
      }
    }
  }
'
```

## Error Handling

### Check exit codes

- Exit 0: success
- Exit 1: general error (API failure, not found, etc.)
- Exit 4: authentication required

### Common error patterns

```bash
# Check if a command succeeded
if gh pr view 42 --json state --jq '.state' 2>/dev/null; then
  echo "PR exists"
else
  echo "PR not found or error"
fi
```

### Rate limiting

GitHub API has rate limits (5000 requests/hour for authenticated users). When scripting bulk operations:

```bash
# Check remaining rate limit
gh api rate_limit --jq '.rate.remaining'
```

## Pagination

For large result sets, use `--limit` or `--paginate`:

```bash
# Limit results
gh issue list --limit 100 --json number,title

# Paginate through all results (gh api only)
gh api repos/owner/repo/issues --paginate --jq '.[].number'
```

Default limit varies by command (usually 30). Always set `--limit` explicitly when you need a specific count.

## Working with Labels, Milestones, and Assignees

```bash
# Add labels
gh issue edit 42 --add-label "bug,priority:high"

# Remove labels
gh issue edit 42 --remove-label "needs-triage"

# Assign
gh issue edit 42 --add-assignee "@me"
gh pr edit 42 --add-reviewer "username"

# Milestones
gh issue edit 42 --milestone "v2.0"
```

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `GH_TOKEN` | Override auth token (useful in CI) |
| `GH_REPO` | Override default repo (equivalent to `-R`) |
| `GH_HOST` | Target GitHub Enterprise (`github.example.com`) |
| `NO_COLOR` | Disable color output |
| `GH_PAGER` | Override pager (set to empty string to disable) |

## Scripting Best Practices

1. **Always set `GH_PAGER=""`** in scripts to prevent pager from blocking.
2. **Use `--json` + `--jq`** rather than text parsing.
3. **Quote all variables** in shell commands to handle spaces in titles/bodies.
4. **Use heredocs for multi-line bodies**:

```bash
gh issue create --title "Release checklist" --body "$(cat <<'EOF'
## Pre-release
- [ ] All tests pass
- [ ] Changelog updated
- [ ] Version bumped

## Post-release
- [ ] Tag created
- [ ] Announcement posted
EOF
)"
```

5. **Check auth before bulk operations**:

```bash
gh auth status || { echo "Not authenticated"; exit 1; }
```

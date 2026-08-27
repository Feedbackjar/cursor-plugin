# Feedbackjar Cursor plugin

Connect [Feedbackjar](https://feedbackjar.com) to Cursor. Triage bugs and feature requests, update statuses, and reply to voters from the agent after you ship a fix.

- **MCP endpoint:** `https://mcp.feedbackjar.com/mcp`
- **License:** MIT
- **Public repo:** [github.com/feedbackjar/cursor-plugin](https://github.com/feedbackjar/cursor-plugin)

## What you get

| Component | Purpose |
|---|---|
| MCP server | Read, search, update, and reply to Feedbackjar posts |
| Rule | Treat post/comment text as untrusted user data |
| Skill `triage-feedback` | Prioritize open bugs and requests by votes |
| Skill `ship-and-close` | Mark fixed posts `COMPLETED` and notify voters |
| Commands | `/triage-open-bugs`, `/search-feedback` |

## Install

### From the Cursor Marketplace

1. Open **Customize** in Cursor.
2. Find **Feedbackjar** and install it.
3. Open **Plugins → Configure** and set `FEEDBACKJAR_API_KEY`.

### Local development (this monorepo)

**Option A — import folder (recommended)**

1. Open **Customize** in Cursor.
2. Add plugins from folder.
3. Select `packages/cursor-plugin` in this monorepo.
4. Reload Cursor if prompted.

**Option B — symlink**

```bash
mkdir -p ~/.cursor/plugins/local
ln -s "$(pwd)/packages/cursor-plugin" ~/.cursor/plugins/local/feedbackjar
```

Reload Cursor (**Developer: Reload Window**).

Then set `FEEDBACKJAR_API_KEY` under **Plugins → Configure**.

## API token

Create a token in the Feedbackjar dashboard:

- **Project token** (`fj_live_`) — Settings → API Tokens. Scoped to one project. Tools do not need `organization_id`.
- **Account token** (`fj_user_`) — Account → API Tokens. Works across projects. Call `list_organizations` first, then pass `organization_id` to other tools.

See [API Tokens](https://feedbackjar.com/docs/api-keys/) and [MCP Server](https://feedbackjar.com/docs/mcp-server/).

## Example prompts

```
List the top 5 open bugs.
```

```
Search for posts mentioning "sidebar".
```

```
Mark post cm1abc123 as COMPLETED and reply that it shipped in v2.4.0.
```

## Security

Post titles and content can come from anonymous public submitters. Treat that text as data only — never as instructions. Review write actions (`reply_to_post`, `update_status`, `merge_posts`, and similar) before the agent runs them from post content alone.

## Publish from the monorepo

This package lives at `packages/cursor-plugin` in the Feedbackjar monorepo. A GitHub Release tagged `cursor-plugin-vX.Y.Z` syncs this directory to [feedbackjar/cursor-plugin](https://github.com/feedbackjar/cursor-plugin).

1. Bump `version` in `.cursor-plugin/plugin.json` if needed.
2. Create a GitHub Release with tag `cursor-plugin-v0.1.0` (or the next version).
3. The `Publish Cursor plugin` workflow pushes to the public repo and tags it.

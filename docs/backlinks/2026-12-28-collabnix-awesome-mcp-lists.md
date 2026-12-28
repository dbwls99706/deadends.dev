# Backlink kit: collabnix/awesome-mcp-lists (Knowledge Management)

- **Date:** 2026-12-28
- **Status:** drafted, awaiting human submission
- **Target:** https://github.com/collabnix/awesome-mcp-lists, `README.md`, section
  `### Knowledge Management` under `## MCP Servers`
- **Fork-and-edit URL:** https://github.com/collabnix/awesome-mcp-lists/edit/main/README.md
  (GitHub forks the repo on first save. Search the page for `**Health Vietnam**`.)

## Why it fits

CONTRIBUTING.md (read 2026-12-28) states the scope:

> This is a curated list of **containerised** (or easily self-hostable / hosted) MCP
> servers, clients, and toolkits.

> **Be runnable** — ideally via Docker, `npx`, `uvx`, `pip`, a hosted endpoint, or a
> documented install path.

deadends.dev installs with `pip` (PyPI `deadends-dev` 0.9.0) and has a hosted
endpoint that answered `tools/list` with 11 tools on 2026-12-28. The list has no
star, fork or age requirement, which matters because we are at 0 stars.

**Comparable entries in the same section:**

- `StatOrigin` (row 10): *"Hosted, read-only remote MCP server (no auth) to search
  sourced industry statistics; each record carries its publisher, source document and
  source sentence"*. Also a source-cited reference dataset served over MCP.
- `Health Vietnam` (row 30, directly above our row): a zero-auth hosted knowledge
  server that links both its GitHub repo and its own site.

## Entry to add

The rule is to add the project as the **last row** of the table and continue the
numbering. Insert this **after row 30, `**Health Vietnam**`**, before the blank line
and `### Multimedia & Design`:

```markdown
| 31 | **deadends.dev** | Source-cited database of approaches known to fail, for AI agents: 2,700+ entries on code errors (Python, Docker, CUDA, Kubernetes) and country-specific rules (visa, banking, legal, emergency numbers), each listing dead ends and workarounds. Run locally over stdio with `pip install deadends-dev` then `deadends-mcp`, or use the hosted endpoint `https://deadends-dev.vercel.app/mcp/` (no auth). MIT | [GitHub](https://github.com/dbwls99706/deadends.dev) · [Site](https://deadends.dev) |
```

- Four columns, bold name, and the `[GitHub](…) · [Site](…)` link cell. Rows 18-20
  use `[Site]` and row 30 pairs two links the same way.
- `[Site](https://deadends.dev)` is a direct link to the domain we need indexed.
- If someone has added a row 31 by then, renumber ours to the next number.
- There is a **second** `### Knowledge Management` table further down, under
  `## Docker MCP Toolkit`. Do not add it there: we are not in the Docker toolkit.

## PR title

```
Add deadends.dev to Knowledge Management
```

The project documents no agent opt-in marker.

## PR body (follows their template)

```markdown
## What does this PR add?

- **Project:** deadends.dev
- **Link:** https://github.com/dbwls99706/deadends.dev
- **Section/category:** MCP Servers → Knowledge Management

## Type of change

- [x] ➕ Add a new MCP server / client / toolkit entry

## Checklist

- [x] I read CONTRIBUTING.md.
- [x] The project isn't already listed (I searched the README).
- [x] I added **one row** to the correct section's table.
- [x] My row has the **same number of columns** as the rest of that table.
- [x] The link works and points to the project itself.
- [x] The description is accurate and free of marketing fluff.

## Anything else?

I maintain this project.
```

## Notes

- Use the vercel.app endpoint exactly as written, with the trailing slash.
  `https://deadends.dev/mcp` still returns 405 (re-checked 2026-12-28).
- The README was searched for `deadends` on 2026-12-28: not listed yet.

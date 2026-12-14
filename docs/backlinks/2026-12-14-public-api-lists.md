# Backlink kit: public-api-lists/public-api-lists (Development)

Status: drafted, awaiting human submission (2026-12-14)

## Target

- Repo: https://github.com/public-api-lists/public-api-lists (default branch
  `master`; "730+ free public APIs across 48 categories", mirrored to
  https://public-api-lists.github.io/public-api-lists/ and a JSON feed)
- File / section: `README.md`, `### Development` (README line ~290)
- Rules: https://github.com/public-api-lists/public-api-lists/blob/master/.github/CONTRIBUTING.md

A separate project from `marcelscruz/public-apis` (kit 2026-11-30), so this is
not a duplicate submission. Like that kit, the entry links `https://deadends.dev`
itself. There is no GitHub repo hop, and there is no star or repo-age gate,
which matters while the repo still has 0 stars.

## Why it fits

Scope, quoted from CONTRIBUTING: "a tool to help the community build
applications and use free, public APIs quickly and easily. Pull requests that
are identified as marketing attempts will not be accepted." The README calls
itself "A hand-curated list of free public APIs".

- Free, no signup: `GET https://deadends.dev/api/v1/index.json` and
  `/api/v1/{domain}/{slug}/{env}.json` work anonymously. There is no paid tier, so
  the "market company APIs that offer paid solutions" exclusion does not apply.
- Comparable entry already in `### Development`:
  `| [AgentDeals](https://agentdeals.dev/api) | Search and compare developer free tiers, startup credits, and pricing changes | No | Yes | Yes |`
  It is a free, no-auth, CORS-enabled curated data API aimed at developers and
  agents, which is deadends.dev's profile. `CueAPI` ("API for AI agents") sits
  in the same section too.
- Section choice: CONTRIBUTING says to "place the listing within the section
  most in line with the services offered". Most canons are code-error lookups,
  so it goes in Development, not Open Data or Government.
- Auth `No`, HTTPS `Yes`.
- CORS `Yes`: checked live on 2026-12-14. Both `https://deadends.dev/` and an
  `/api/v1/*.json` canon return `access-control-allow-origin: *`.
- `deadends` does not appear in the README (searched the raw file 2026-12-14).
  Search the repo's open PRs for "deadends" before opening one (this session
  cannot).

## Entry to add

```markdown
| [Deadends](https://deadends.dev) | Failure knowledge for AI agents: code errors and country rules, each with dead ends, workarounds and cited sources | No | Yes | Yes |
```

The entry is built to pass the repo's CI (`.github/scripts/validate_pr.py`):

- It has 5 columns, and Auth/HTTPS/CORS use only the accepted values (`No`, `Yes`, `Yes`).
- "Description must not end with punctuation": it ends in `sources`.
- Name is `Deadends`, not `deadends.dev`, matching how neighbours drop the TLD.
- Neighbouring rows are space-padded to align columns. The validator only parses
  the cells, so single-space padding (as in CONTRIBUTING's NASA example) is
  fine. Optional: run `python3 .github/scripts/sort_entries.py` locally to check order.

## Where to insert

The sort is case-insensitive (`extract_sort_key` lowercases the name). In
`### Development`, `cueapi` < `deadends` < `digitalocean status`, so insert
directly **after**:

```markdown
|                                [CueAPI](https://docs.cueapi.ai)                                     | Execution accountability API for AI agents with scheduling, verification, and outcome confirmation  |    `apiKey`     |  Yes  | Unknown |
```

and directly before the `[DigitalOcean Status]` row.

## PR

- Fork-and-edit (GitHub forks automatically on first edit):
  https://github.com/public-api-lists/public-api-lists/edit/master/README.md
- Title: `Add Deadends to Development`
- Body:

  > Adds Deadends (https://deadends.dev), a free, no-auth JSON API of
  > structured failure knowledge: for a given code error or country-specific
  > rule, what fails (dead ends), what works (workarounds), and the cited
  > sources. Example: `GET https://deadends.dev/api/v1/index.json`. No paid tier.
  > CORS `*` verified with `curl -sI`.

- One entry, one section, well under the 5-entry / 3-section PR limit.
  Squash to one commit (CONTRIBUTING asks for it). The web editor already does this.

## After submitting

Update the row in `docs/backlinks/README.md` to `submitted, awaiting review`
(or `merged` / `rejected - <reason>` once known).

## Targets considered and rejected this run

- `AlexMili/Awesome-MCP` (AI, Agents & Memory): a good topical fit, since it
  already lists `Free LLM API Hub`, a read-only dataset MCP server with source
  pages and verification dates. But CONTRIBUTING's automated checks close any PR
  whose repo has fewer than **10 stars** ("closed automatically"), and ours has 0.
  Its "if you removed the MCP server, would the project lose its purpose?" test
  is also a stretch for a site-plus-API project. Revisit only once the repo
  passes 10 stars.
- `SecretiveShell/Awesome-llms-txt`: entries link `/llms.txt`, which is
  robots-disallowed for Googlebot, so the link carries no indexing value. The
  list's neighbours (IPTV resellers and the like) make it a poor association.
- `ever-works/awesome-mcp-servers`: generated by the Ever Works directory
  platform, with no PR path for entries.
- `PipedreamHQ/awesome-mcp-servers`: lists Pipedream's own hosted integrations
  only (2,595 `mcp.pipedream.com` links).
- `chatmcp/mcp-directory`: source code for mcp.so, not a list. Submission is
  through the mcp.so site.

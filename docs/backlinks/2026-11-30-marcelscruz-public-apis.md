# Backlink kit: marcelscruz/public-apis (Development)

Status: drafted, awaiting human submission (2026-11-30)

## Target

- Repo: https://github.com/marcelscruz/public-apis (actively curated fork of
  the original `public-apis` list. Entries are mirrored to publicapis.dev,
  and the linked homepage becomes the listing's screenshot there.)
- File / section: `README.md`, `### Development` (README line ~660)
- Rules: https://github.com/marcelscruz/public-apis/blob/main/CONTRIBUTING.md

This is the first non-MCP channel in a while. Every kit since 2026-10-05 has
gone to an MCP list. This one targets developers looking for a free JSON API,
and the entry links `https://deadends.dev` itself, with no GitHub repo hop.

## Why it fits

CONTRIBUTING's "What we accept" criteria, verbatim, checked against the live
site on 2026-11-30:

| Criterion (quoted) | deadends.dev |
| --- | --- |
| "Self-serve ... A stranger must be able to go from the docs to a working call on their own" | No signup. `GET https://deadends.dev/api/v1/index.json` works anonymously. |
| "Publicly reachable and documented ... If its Auth and CORS behaviour cannot be determined from the docs, it does not qualify" | The homepage documents `/api/v1/index.json`, `match.json`, `{domain}/{slug}/{env}.json`, `countries.json`, `stats.json`, `openapi.json` and states "No auth". |
| "Custom domain required" (`vercel.app`, `github.io` ... not accepted) | Served from `deadends.dev`. **Do not** link the `deadends-dev.vercel.app` MCP endpoint here. |
| "Clean URLs" (no query string) | `https://deadends.dev` |
| "Main product only" | The dataset/API is the product. |

- CORS: verified live on 2026-11-30, `curl -sI -H "Origin: https://example.com"
  https://deadends.dev/api/v1/index.json` returns `access-control-allow-origin: *`,
  so the `CORS` column is `Yes`.
- Auth: none, so the column is `No`, one of the accepted values.
- Comparable entries already in `### Development`:
  - `| [AgentSandboxes](https://agentsandboxes.fyi) | Directory of cloud sandbox providers for AI agents with source-linked specs | No | Yes |`
  - `| [Agent Nexus](https://agentnexus.app) | Continuously probed registry of APIs, MCP servers and CLIs callable by agents | No | Yes |`
  Both are curated, source-linked data built for AI agents, served with no auth
  and with CORS, which is exactly deadends.dev's profile.
- Section choice: CONTRIBUTING says to "place the listing within the section
  most in line with the services offered". The bulk of the canons are code-error
  lookups, so it goes in Development, not Open Data or Government.
- `deadends` does not appear in the README (searched the raw file 2026-11-30).
  The guidelines also say to search previous PRs and issues for duplicates. Do
  that on GitHub before opening the PR (this session cannot search other repos).

## Entry to add

```markdown
| [Deadends](https://deadends.dev) | Failure knowledge for AI agents: code errors and country rules (visas, banking, emergency numbers), each with dead ends, workarounds and cited sources | No | Yes |
```

- Description is 150 characters, under the 160-character limit.
- Name follows the rules: no TLD ("Don't mention the TLD") and no trailing "API".
- Columns are padded with one space on each side, matching neighbouring rows.

## Where to insert

"Continue to follow the alphabetical ordering", and the existing sort ignores
case (`Data and APIs`, `Databricks`, `DATPAQ`, `Deed`). Insert directly **after**:

```
| [DATPAQ](https://datpaq.com) | Developer-first APIs. Enterprise-ready infrastructure. Sampla data, avatars, image processing and a lot more. | `apiKey` | Yes |
```

and **before**:

```
| [Deed](https://deed.page) | Publish HTML or a static folder to a permanent HTTPS subdomain with one PUT and no signup; also served as a remote MCP server | No | Yes |
```

(`datpaq` < `deadends` < `deed`.) The diff must be that single line. Edit
`README.md` only and never touch `/db`, which is auto-generated.

## PR title

The guidelines require the format `Add Api-name API`, so use:

```
Add Deadends API
```

Commit message (the guidelines ask for a descriptive one, squashed to a single commit):

```
Add Deadends API to Development
```

## PR body

The repo's PR template is a checklist. Tick every box. All apply, and none
creates a new category:

```markdown
- [x] My submission meets the What we accept criteria in the contributing guide
- [x] My submission is formatted according to the guidelines in the contributing guide
- [x] My addition is ordered alphabetically
- [x] My submission has a useful description
- [x] The URL starts with `https://` and points to the API's homepage (not a deep link, docs page or subdomain), where applicable
- [x] The description is under 160 characters, so it fits the listing card
- [x] Each table column is padded with one space on either side
- [x] I have searched the repository for any relevant issues or pull requests
- [x] Any category I am creating has the minimum requirement of 3 items
- [x] All changes have been squashed into a single commit

Free, no-auth JSON API (`/api/v1/index.json`, `/api/v1/match.json`, OpenAPI 3.1
spec at `/api/v1/openapi.json`) over a dataset of known dead ends (fixes that
fail) and working workarounds for code errors and country-specific rules. CORS:
`access-control-allow-origin: *`.
```

Note: CONTRIBUTING says "Submissions are reviewed by an automated reviewer
first - a bot account may comment on, approve, or close your pull request". If
the bot objects, read its reason before re-pitching and record it here as
`rejected - <reason>`.

## Fork-and-edit link

https://github.com/marcelscruz/public-apis/edit/main/README.md

Opening it forks the repo automatically. Press Ctrl+F for `[DATPAQ]`, paste the
line below it, choose "Create a new branch ... and start a pull request", and
use the title above.

## Targets considered and rejected this run

- `wong2/awesome-mcp-servers`: README says "We do not accept PRs", and
  submissions go through the mcpservers.org/submit web form instead. That form
  is a separate 2-minute human task if wanted, but it is not a PR kit.
- `jaw9c/awesome-remote-mcp-servers`: its quality criteria require "OAuth 2.0
  or API Key support" and prefer official, company-maintained servers. Our
  remote endpoint is open (no auth) and lives on `vercel.app`, so pitching it
  would be a stretch. Skip.

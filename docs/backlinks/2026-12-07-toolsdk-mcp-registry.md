# Backlink kit: toolsdk-ai/toolsdk-mcp-registry (Knowledge & Memory)

Status: drafted, awaiting human submission (2026-12-07)

## Target

- Repo: https://github.com/toolsdk-ai/toolsdk-mcp-registry (6,275 servers as of
  2026-12-07; catalog published at https://toolsdk-ai.github.io/toolsdk-mcp-registry/
  and as a JSON index that agents and the ToolSDK gateway consume)
- Location: a **new file** `packages/knowledge-memory/deadends-dev.json`. This is not
  a README line: the README and `indexes/` are generated, and CONTRIBUTING says
  "must not be edited to add a server".
- Rules: https://github.com/toolsdk-ai/toolsdk-mcp-registry/blob/main/docs/CONTRIBUTING.md

## Why it fits

- Stated scope of the category (`config/categories.mjs`), quoted:
  `knowledge-memory` = "Store and query structured information for AI models to use
  across sessions." deadends.dev is a queryable structured dataset served to agents
  over MCP, the same category the 2026-08-17 punkpeye kit (merged) used.
- Source requirements, quoted: "A local entry needs a public package or Docker image
  whose name and command can be verified." `deadends-dev` 0.9.0 is on PyPI (MIT),
  and its `deadends-dev` console script (`mcp.server:main`) matches the package
  name, so `uvx deadends-dev` starts the server.
- "Agent-assisted submissions are welcome" (README, Contributing & Community).
- Comparable entries already listed with `"runtime": "python"` and the same minimal shape:
  - `packages/art-and-culture/biomcp-python.json` (BioMCP): read-only structured
    lookups over cited biomedical sources, the closest analogue.
  - `packages/browser-automation/mcp-server-fetch.json` (official Fetch server).
  - In `knowledge-memory` itself (259 entries): `@modelcontextprotocol/server-memory`,
    `mcp-rememberizer-vectordb`, `sourcesage`.
- Duplicate check: `deadends` appears nowhere in `docs/ALL-MCP-SERVERS.md` or the
  published `indexes/packages-list.json` (both searched 2026-12-07), so the identity
  `deadends-dev` is new.
- Verified live 2026-12-07: `tools/list` on the server returns 11 tools, and the
  env var names/defaults below match `mcp/server.py`.

Backlink caveat: the generated catalog links the `url` field, which per the schema is
"Official package or source repository URL", so the link is the GitHub repo, not
`deadends.dev`. The repo README links the site. Do not put `deadends.dev` in `url`;
reviewers check it against the official source.

## File to add

`packages/knowledge-memory/deadends-dev.json`:

```json
{
  "type": "mcp-server",
  "name": "deadends.dev",
  "packageName": "deadends-dev",
  "description": "Structured failure knowledge for AI agents: looks up known dead ends (fixes that fail) and working workarounds for 2,700+ code errors and country-specific rules (visas, banking, emergency numbers), each with cited sources. Read-only except an optional outcome report.",
  "url": "https://github.com/dbwls99706/deadends.dev",
  "readme": "https://github.com/dbwls99706/deadends.dev#readme",
  "runtime": "python",
  "license": "MIT",
  "env": {
    "DEADENDS_PREFERRED_DOMAINS": {
      "description": "Comma-separated list of domains to boost in lookup results (e.g. python,docker).",
      "required": false
    },
    "DEADENDS_MAX_RESULTS": {
      "description": "Maximum number of results returned per lookup (1-20).",
      "required": false,
      "default": "10"
    },
    "DEADENDS_VERBOSE": {
      "description": "Set to false to omit detailed workaround text from responses.",
      "required": false,
      "default": "true"
    }
  }
}
```

- Strict schema: every field above is in the allowed list (`type`, `name`,
  `packageName`, `description`, `url`, `readme`, `runtime`, `license`, `env`).
- No secrets. Optional env vars carry `"required": false`, and defaults are given only
  where the server has one.
- Local entry, not remote. A `@toolsdk-remote/deadends-dev` entry pointing at
  `https://deadends-dev.vercel.app/mcp/` would also be valid, but submit **one** entry.
  Never use `https://deadends.dev/mcp`, which is GitHub Pages and does not answer.

## Where to insert

There is no ordering to follow. It is a standalone file directly in
`packages/knowledge-memory/`, because nested directories are not supported.

## Steps (about 5 minutes)

1. **Star** https://github.com/toolsdk-ai/toolsdk-mcp-registry from the dbwls99706
   account. This is required: the PR template's only checkbox confirms it, and
   CONTRIBUTING says agents may not do it without the owner's authorization.
2. Open the prefilled new-file link (it forks the repo and fills both the filename
   and the content):

   https://github.com/toolsdk-ai/toolsdk-mcp-registry/new/main/packages/knowledge-memory?filename=deadends-dev.json&value=%7B%0A%20%20%22type%22%3A%20%22mcp-server%22%2C%0A%20%20%22name%22%3A%20%22deadends.dev%22%2C%0A%20%20%22packageName%22%3A%20%22deadends-dev%22%2C%0A%20%20%22description%22%3A%20%22Structured%20failure%20knowledge%20for%20AI%20agents%3A%20looks%20up%20known%20dead%20ends%20%28fixes%20that%20fail%29%20and%20working%20workarounds%20for%202%2C700%2B%20code%20errors%20and%20country-specific%20rules%20%28visas%2C%20banking%2C%20emergency%20numbers%29%2C%20each%20with%20cited%20sources.%20Read-only%20except%20an%20optional%20outcome%20report.%22%2C%0A%20%20%22url%22%3A%20%22https%3A%2F%2Fgithub.com%2Fdbwls99706%2Fdeadends.dev%22%2C%0A%20%20%22readme%22%3A%20%22https%3A%2F%2Fgithub.com%2Fdbwls99706%2Fdeadends.dev%23readme%22%2C%0A%20%20%22runtime%22%3A%20%22python%22%2C%0A%20%20%22license%22%3A%20%22MIT%22%2C%0A%20%20%22env%22%3A%20%7B%0A%20%20%20%20%22DEADENDS_PREFERRED_DOMAINS%22%3A%20%7B%0A%20%20%20%20%20%20%22description%22%3A%20%22Comma-separated%20list%20of%20domains%20to%20boost%20in%20lookup%20results%20%28e.g.%20python%2Cdocker%29.%22%2C%0A%20%20%20%20%20%20%22required%22%3A%20false%0A%20%20%20%20%7D%2C%0A%20%20%20%20%22DEADENDS_MAX_RESULTS%22%3A%20%7B%0A%20%20%20%20%20%20%22description%22%3A%20%22Maximum%20number%20of%20results%20returned%20per%20lookup%20%281-20%29.%22%2C%0A%20%20%20%20%20%20%22required%22%3A%20false%2C%0A%20%20%20%20%20%20%22default%22%3A%20%2210%22%0A%20%20%20%20%7D%2C%0A%20%20%20%20%22DEADENDS_VERBOSE%22%3A%20%7B%0A%20%20%20%20%20%20%22description%22%3A%20%22Set%20to%20false%20to%20omit%20detailed%20workaround%20text%20from%20responses.%22%2C%0A%20%20%20%20%20%20%22required%22%3A%20false%2C%0A%20%20%20%20%20%20%22default%22%3A%20%22true%22%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A

   If the prefill gets mangled, use the plain link
   https://github.com/toolsdk-ai/toolsdk-mcp-registry/new/main/packages/knowledge-memory
   and paste the JSON above as `deadends-dev.json`.
3. Commit to a new branch and choose "Propose new file". Then open the PR with the
   title and body below.

Optional: from a local clone, run `node scripts/validate-registry.mjs --base origin/main`
(Node built-ins only, no install). CI runs the same check on the PR.

## PR title

The repo has no title marker convention, so use a plain title:

```
Add deadends-dev MCP server (knowledge-memory)
```

## PR body

Mirrors `.github/PULL_REQUEST_TEMPLATE.md`. Tick the box only after the Star is in place.

```markdown
## Summary

Adds `packages/knowledge-memory/deadends-dev.json` for deadends.dev, a read-only MCP server
(11 tools) that returns known dead ends and working workarounds for code errors and
country-specific rules, each with cited sources.

- PyPI package: https://pypi.org/project/deadends-dev/ (MIT, console script `deadends-dev`)
- Source / docs: https://github.com/dbwls99706/deadends.dev
- Also listed in the official MCP Registry as `dev.deadends/deadends-dev`

Found the registry via another MCP directory.

## Server Submission Checklist

- [x] I have starred [toolsdk-ai/toolsdk-mcp-registry](https://github.com/toolsdk-ai/toolsdk-mcp-registry) from the submitting account before opening this PR (an existing Star counts).
```

## Targets considered and rejected this run

- `awesomedata/awesome-public-datasets` (via `awesomedata/apd-core`, `core/Software/`):
  the dataset genuinely qualifies (2,700+ CC BY 4.0 JSON records). But CONTRIBUTING
  requires pointing "directly at that repository rather than the page that uses the
  datasets", so the entry could not link `deadends.dev`. It also warns in red:
  "If the dataset appears to exist primarily to send traffic to your website, it'll
  likely be rejected as promotion", calling this out as common "with agent-created
  datasets". A drip-campaign submission is exactly that profile. Skip it unless a
  human wants to submit it as a dataset in its own right, linking the GitHub repo.

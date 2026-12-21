# Backlink kit: yzfly/Awesome-MCP-ZH (🧠 知识、记忆与 RAG)

- **Date:** 2026-12-21
- **Status:** drafted, awaiting human submission
- **Target:** https://github.com/yzfly/Awesome-MCP-ZH, `README.md`, section
  `### 🧠 知识、记忆与 RAG` (under `## MCP 服务器精选列表`)
- **Fork-and-edit URL:** https://github.com/yzfly/Awesome-MCP-ZH/edit/master/README.md
  (GitHub forks the repo on first save. Search the page for `[Dawnmere]`.)

## Why it fits

This is a Chinese-language MCP server list that is actively maintained. Its README
covers the 2026-07-28 MCP spec, and its CONTRIBUTING.md (read 2026-12-21) sets these
inclusion criteria:

> 真实可验证的 MCP Server / Client / 资源：有公开仓库或可访问的官方文档，能看到实际的 MCP 实现
> 可安装 / 可调用：提供 npm / PyPI 包、可执行命令，或稳定可访问的远程端点
> 对中文用户有价值：通用工具、中文场景工具（国内平台、中文数据源等）尤其受欢迎。
> 注：Star 数不是硬性门槛

The section's scope line is *"让 AI 拥有长期记忆、能够基于特定知识库回答问题等"*
(answering from a specific knowledge base). deadends.dev is exactly that: a
knowledge base that agents query over MCP.

- **Real MCP implementation:** `mcp/server.py`, 11 tools, MIT, on PyPI as
  `deadends-dev`, and listed in the official MCP Registry as `dev.deadends/deadends-dev`.
- **Value for Chinese users:** 36 canons are scoped to `cn` / `hk` / `tw`. They
  cover gift taboos, legal red lines, emergency numbers and similar topics. That
  is the kind of country-specific content where generic LLM advice goes wrong.
- **No star gate**, which matters because we are at 0 stars (see the tracker's
  traction blocker).
- **Comparable entry in the same section:** `[Ditto]` (Python, PyPI package,
  official MCP Registry, tool count in its remarks). It also sits right next to
  our insertion point. `[graphrag-ts]` is another close neighbour: a structured
  evidence store that returns verdicts with source tiers.

An earlier note (2026-11-09 kit) set this list aside only because it is in Chinese.
On re-reading, CONTRIBUTING explicitly welcomes general-purpose tools, so the
language alone is not a reason to skip it.

## Entry to add

The ordering rule (CONTRIBUTING): *按字母/拼音顺序就近插入*. The section's
alphabetical run goes `… ZengLiangYi/ChatCrystal`, `Dawnmere`, `Ditto`,
`DNA Memory` …. Insert the new row **after the `[Dawnmere](...)` row and before
the `[Ditto](...)` row** (dawnmere < deadends < ditto):

```markdown
| [deadends.dev](https://github.com/dbwls99706/deadends.dev) | 面向 AI Agent 的结构化“失败知识库”：2,700+ 条带来源引用的条目，记录已知会失败的做法（dead ends，附失败率）与可行替代方案（workarounds，附成功率），覆盖 54 个领域：Python、Docker、CUDA、Kubernetes 等代码报错，以及 64 个国家/地区的签证、银行、法律、文化禁忌、急救电话等现实规则（含中国大陆、香港、台湾）；Agent 可按报错信息正则匹配、按国家查询或遍历错误转移图。 | 官方实现 🎖️, Python 开发 🐍, 本地运行 🏠, MIT, PyPI: `pip install deadends-dev` 后运行 `deadends-mcp`（stdio）, 官方 MCP Registry（`dev.deadends/deadends-dev`）, 11 个工具（10 个只读查询 + `report_outcome` 结果反馈）, 官网 https://deadends.dev。 |
```

The row follows the three-column `| 名称 | 中文介绍 | 备注 |` format and the remark
tags from CONTRIBUTING (官方实现 🎖️ / Python 开发 🐍 / 本地运行 🏠). The name links to
the GitHub repo, as the list's legend asks. The bare `官网 https://deadends.dev` in
the remarks follows the `Senrelay` row's precedent, and GitHub autolinks it. That
gives a crawlable link to the site itself, not only to the repo.

## PR title

```
新增 deadends.dev 到 🧠 知识、记忆与 RAG
```

This matches CONTRIBUTING's example format `新增 XXX 到 🔍 搜索`. The list has no
agent opt-in marker. Keep the PR to this one row ("一个 PR 尽量只做一件事").

Suggested PR body (optional):

```
新增 deadends.dev：面向 AI Agent 的结构化失败知识库 MCP 服务器（Python / PyPI `deadends-dev` / 官方 MCP Registry `dev.deadends/deadends-dev`，MIT，11 个工具）。含 36 条中国大陆、香港、台湾相关条目。按字母顺序插入在 Dawnmere 与 Ditto 之间。
```

## Notes

- **Do not add the remote endpoint.** CONTRIBUTING rejects "临时部署地址". The only
  working remote is `https://deadends-dev.vercel.app/mcp/`, and
  `https://deadends.dev/mcp` is dead (see README.md tracker). Keep the entry on the
  PyPI/stdio install path.
- The tool count (11) matches the README badge and `mcp/server.py`. CONTRIBUTING
  explicitly rejects entries whose tool counts contradict each other.

# Viacheslav Bochkarev — ViBo, memory for AI agents

An agent forgets everything between sessions. It re-reads the same files, repeats the same failed
approach, and still starts the next session from zero — while web search and long transcripts eat a
large share of its context window.

ViBo gives an agent a persistent memory with three layers (facts, project context, long-term lessons),
recall by meaning instead of by filename, and compressed web search. One local file, no vector
database to operate. Ships as a Python library and an MCP server.

**A handoff in three steps**

1. The agent finishes a session and saves what mattered: decisions, paths, gotchas.
2. The next session recalls that context by meaning.
3. It continues the work instead of rediscovering it.

## Start here

- **Python** — `pip install vibo-memory`
- **MCP** — `npx -y @vibo-dev/vibo-mcp` (Claude Desktop, Cursor, or any MCP client)

Setup and configuration: [wwwvibo.com/setup](https://wwwvibo.com/setup/)

## Memory stack

| Project | What it does | Install | Status |
|---|---|---|---|
| [ViBo-memory](https://github.com/vnbochkarev-netizen/ViBo-memory) | Persistent L1/L2/L3 memory and web-search compression for agents | `pip install vibo-memory` | beta |
| [vibo-mcp](https://github.com/vnbochkarev-netizen/vibo-mcp) | The same memory for MCP agents | `npx -y @vibo-dev/vibo-mcp` | beta |
| [vibo-memory-protocol](https://github.com/vnbochkarev-netizen/vibo-memory-protocol) | The layer model, recall rules and secret-as-pointer design, written down so it can be reimplemented | — | design |
| [vibo-skills](https://github.com/vnbochkarev-netizen/vibo-skills) | Memory, search, archive, privacy and handoff as `SKILL.md` definitions | — | experimental |
| [haystack-vibo](https://github.com/vnbochkarev-netizen/haystack-vibo) | Persistent memory for Haystack pipelines | from source | experimental |
| [n8n-nodes-vibo](https://github.com/vnbochkarev-netizen/n8n-nodes-vibo) | ViBo memory as an n8n node | from source | experimental |
| [vibo-selfdeed](https://github.com/vnbochkarev-netizen/vibo-selfdeed) | GRILL and MISSION: sharpen the request, run the task, keep the lesson | — | experimental |

## Tools that stand on their own

| Project | What it does | Status |
|---|---|---|
| [ViBo-SkillQA](https://github.com/vnbochkarev-netizen/ViBo-SkillQA) | QA and certification for agent skills: seven checks, a grade, a SHA-256-bound certificate | beta |
| [skill-injection-scanner](https://github.com/vnbochkarev-netizen/skill-injection-scanner) | Finds hidden instructions and prompt injection inside skill files before they reach the agent | beta |
| [memory-shield](https://github.com/vnbochkarev-netizen/memory-shield) | Snapshots, poison-scans and audits agent memory | beta |
| [context-compactor](https://github.com/vnbochkarev-netizen/context-compactor) | Turns a long session into a short handoff memo | beta |
| [cloudarc](https://github.com/vnbochkarev-netizen/cloudarc) | Packs a large folder into one archive at bounded memory use, reads its index over HTTP | beta |
| [cloudarc-bounded-memory-benchmark](https://github.com/vnbochkarev-netizen/cloudarc-bounded-memory-benchmark) | Benchmark harness and CI gates for CloudArc pack/unpack SLOs | harness |
| [vibocode-mcp](https://github.com/vnbochkarev-netizen/vibocode-mcp) | Two MCP tools instead of an API catalog: search finds endpoints, run executes sandboxed Python | experimental |

## Links

- Website — [wwwvibo.com](https://wwwvibo.com)
- Setup — [wwwvibo.com/setup](https://wwwvibo.com/setup/)
- Python package — [pypi.org/project/vibo-memory](https://pypi.org/project/vibo-memory/)
- npm package — [@vibo-dev/vibo-mcp](https://www.npmjs.com/package/@vibo-dev/vibo-mcp)

## Feedback

Open an issue in the repository you are using. Bugs with a reproduction are read first.

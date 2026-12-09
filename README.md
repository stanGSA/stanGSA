### Hi, I'm Stan 👋

I build **reliable AI agent systems** — focusing on framework-free agent harnesses, deterministic fact verification, long-term memory consistency, and MCP tooling.

---

### Featured Work

#### 🔮 [ZhiMing](https://github.com/stanGSA/ZhiMing) — *Creator*
[![GitHub Stars](https://img.shields.io/github/stars/stanGSA/ZhiMing?style=flat-square)](https://github.com/stanGSA/ZhiMing/stargazers)
[![Live Demo](https://img.shields.io/badge/Live_Demo-zhiming.mom-0f766e?style=flat-square)](https://zhiming.mom)
[![MCP](https://img.shields.io/badge/MCP-10_Deterministic_Tools-3b82f6?style=flat-square)](https://github.com/stanGSA/ZhiMing)

A **framework-free Python multi-agent harness & MCP server** (no LangChain, no LangGraph) built around deterministic calculation plugins and code-level fact verification.
- **Harness engineering**: Hand-written async `TaskGroup` agent loop, guard-before-cache authorization, hierarchical token budgets & deadlines, and isolated specialist sub-sessions.
- **Anti-hallucination**: Symbolic facts are computed deterministically; every fact and `ref_id` cited by the LLM is verified item-by-item in code before delivery.
- Listed in [`TensorBlock/awesome-mcp-servers`](https://github.com/TensorBlock/awesome-mcp-servers/pull/7149).

#### 🎯 [TechSpar](https://github.com/AnnaSuSu/TechSpar) — *Core Contributor (#2 by commits, 15 merged PRs)*
[![GitHub Stars](https://img.shields.io/github/stars/AnnaSuSu/TechSpar?style=flat-square)](https://github.com/AnnaSuSu/TechSpar/stargazers)
[![Website](https://img.shields.io/badge/App-techspar.cn-6366f1?style=flat-square)](https://techspar.cn)

An AI technical interview training system with long-term memory, live Copilot assistance, and desktop/web clients (`TypeScript` / `Bun` / `Electron`).
- **Memory & User Profile**: Built JD-predicted weak-point isolation & verification ([#108](https://github.com/AnnaSuSu/TechSpar/pull/108)), same-session improvement evidence ([#107](https://github.com/AnnaSuSu/TechSpar/pull/107)), embedding failure compensation & deduplication ([#109](https://github.com/AnnaSuSu/TechSpar/pull/109)), safe embedding index rebuilds ([#96](https://github.com/AnnaSuSu/TechSpar/pull/96)), and live-session review feedback loops ([#93](https://github.com/AnnaSuSu/TechSpar/pull/93)).
- **Contracts & Reliability**: Tightened HTTP/WebSocket/SSE API contracts & boundary fixtures ([#74](https://github.com/AnnaSuSu/TechSpar/pull/74), [#76](https://github.com/AnnaSuSu/TechSpar/pull/76), [#78](https://github.com/AnnaSuSu/TechSpar/pull/78)), enforced structured LLM output validation before persistence ([#79](https://github.com/AnnaSuSu/TechSpar/pull/79)), hardened auth/upload/task leases ([#87](https://github.com/AnnaSuSu/TechSpar/pull/87)), and fixed Windows audio capture lifecycle ([#98](https://github.com/AnnaSuSu/TechSpar/pull/98)).

---

### Also Building

- 📄 **[Paper-gleaner](https://github.com/stanGSA/Paper-gleaner)** — Fork-and-run serverless arXiv paper tracking agent powered by GitHub Actions. Combines embedding coarse filtering + LLM reranking, Git-backed file memory updated from 👍/👎 feedback, Issue slash commands (`/deep`, `/compare`, `/ask`), Feishu/WeCom/Email notifications, and Claude Code Skill / MCP server support.

---

### Open Source Contributions

| Project | Contribution | PRs |
| :--- | :--- | :--- |
| **[bytedance/deer-flow](https://github.com/bytedance/deer-flow)** | Bounded viewed image context per model request in agents; fixed complete persisted conversation history export in frontend | [#6828](https://github.com/bytedance/deer-flow/pull/6828) · [#6530](https://github.com/bytedance/deer-flow/pull/6530) |
| **[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** | Moving ACP runner tool discovery guidance to MCP instructions *(in review)* | [#3416](https://github.com/langbot-app/LangBot/pull/3416) |

---

### Engineering Focus

`Python` · `TypeScript` · `FastAPI` · `Asyncio` · `Multi-Agent Harness` · `MCP` · `Deterministic Guardrails` · `Agent Memory` · `SQLite / FTS5`

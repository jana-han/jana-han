# Janahan Thavendran

**Senior Technical Product Leader** · Applied AI & Payments · Dubai

I build and ship product for production AI and payments platforms. In AI, I focus on what decides whether it holds up in production: testing, cost, guardrails and human review. In payments, I take a business from launch to scale and keep every transaction matched to the books. I've built AI products since 2017, started as a software engineer, and I still build.

**Selected impact**
- 2x leads closed with a RAG sales assistant (Prodaptix, contract product role; I owned the product)
- 30–40% lower AI cost per conversation on the same assistant, through model routing and bounded context
- $50M monthly GMV within 6 months from a PayFac launched from $0 (Delivery Hero company outcome, I led product strategy and launch)
- 85% fewer payments that didn't match the books, with reconciliation built as a service
- Managed 10 people (6 PMs, 2 designers, 2 analysts) at Delivery Hero, co-owning the payments P&L across 10+ markets

**Platform foundation** (supporting capability): the multi-tenant platform behind 8,000 merchants, open APIs and a developer portal, and 50+ partner integrations.

**Hands-on with** Python · SQL · MCP · RAG and evals · Claude · Cursor · n8n

**Currently exploring** evaluation for multi-step agents, and what payments infrastructure teaches us about making agents safe

**What's here: making AI agents reliable with real tools**

| Layer | Project | What it does |
| --- | --- | --- |
| What the agent can reach | [`MCPHub`](https://github.com/jana-han/MCPHub-MCP-Server-Registry) | MCP server registry and gateway: per-agent tool grants, human approval for risky tools, a log of every call |
| What the agent reads | [`MCP-ErrorShield`](https://github.com/jana-han/MCP-ErrorShield) | Stdio proxy that strips human-only steps from MCP tool errors, or (opt-in) rewrites them into a next step. On npm |
| What actually runs | [`LLM_ToolCall`](https://github.com/jana-han/LLM_ToolCall) | Governed tool calling in Python and TypeScript: the model proposes, deterministic code decides. Approvals, safe retries, audit. On PyPI and npm |
| A real domain | [`payments-ops-mcp`](https://github.com/jana-han/payments-ops-mcp) | MCP server that reconciles ledger, payment provider and bank, triages chargebacks and never moves money |

**Also building**
- [`rag-production-kit`](https://github.com/jana-han/rag-production-kit): hybrid search for documents, SQL for tables, checks on every answer, and "not found" over an unsupported answer
- [`HybridLLM`](https://github.com/jana-han/Mobile-On-Device-LLM): Kotlin and Swift SDKs that route between on-device and cloud models (not yet run on phones)
- [`Order assistant on Google ADK`](https://github.com/jana-han/googleADK): a multi-agent reference app with rules in code, guardrails, evals and per-agent token logging

All are my own projects: early and not yet run in production.

**Upstream:** merged a pagination cursor fix into [`mcp-go`](https://github.com/mark3labs/mcp-go/pull/1683)

**Site:** [janahan.io](https://janahan.io) · **Writing:** [janahan.io/blog](https://janahan.io/blog) · **Architecture log:** [janahan.io/architecture](https://janahan.io/architecture)
**Open to** full-time Product and Product & Technology roles across Applied AI and payments · Dubai, UAE and remote · [LinkedIn](https://www.linkedin.com/in/tjanahan) · [CV](https://janahan.io/cv)

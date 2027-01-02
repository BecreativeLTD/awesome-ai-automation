<div align="center">

# Awesome AI Automation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A curated list of the open-source tools we actually reach for when building AI automation for businesses: n8n, Claude, MCP, agents, scraping, memory and the plumbing that keeps them reliable in production.**

Curated by [PURIST](https://www.purist.online) · Every entry checked by hand · Archived projects removed

</div>

---

Each entry links to its authors' repository and carries one line of practical opinion: what it is good for, and when to pick it. No affiliate links, no paid placements.

## Contents

- [Workflow automation platforms](#workflow-automation-platforms)
- [n8n resources](#n8n-resources)
- [Claude and Claude Code](#claude-and-claude-code)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [Agent frameworks](#agent-frameworks)
- [Visual AI app builders](#visual-ai-app-builders)
- [Browser and web data](#browser-and-web-data)
- [Memory and knowledge](#memory-and-knowledge)
- [Durable execution and orchestration](#durable-execution-and-orchestration)
- [Local and self-hosted models](#local-and-self-hosted-models)
- [Gateways, observability and testing](#gateways-observability-and-testing)
- [Data backends for automations](#data-backends-for-automations)
- [How to choose](#how-to-choose)

## Workflow automation platforms

- [n8n](https://github.com/n8n-io/n8n) - Fair-code workflow automation with native AI nodes. The best balance of visual building and real code when you need to self-host and own the data.
- [Activepieces](https://github.com/activepieces/activepieces) - Open-source Zapier-style builder with a large catalogue of pieces exposed as MCP servers. Friendly for non-technical teams.
- [Windmill](https://github.com/windmill-labs/windmill) - Code-first scripts, flows and internal apps on a fast self-hosted engine. Pick it when your team prefers TypeScript or Python over drag and drop.
- [Huginn](https://github.com/huginn/huginn) - The original self-hosted "agents that watch and act". Still excellent for monitoring sites, feeds and APIs on a schedule.
- [Kestra](https://github.com/kestra-io/kestra) - Declarative YAML orchestration across data and business workflows. Strong when automations must sit next to data pipelines.

## n8n resources

- [n8n MCP](https://github.com/czlonkowski/n8n-mcp) - Lets Claude and other assistants read, build and debug n8n workflows. The fastest way to pair an AI coding agent with n8n.
- [Self-hosted AI Starter Kit](https://github.com/n8n-io/self-hosted-ai-starter-kit) - Official Docker template: n8n, a local model runtime and a vector store in one command. Ideal for private prototypes.
- [n8n workflows collection](https://github.com/Zie619/n8n-workflows) - A very large searchable collection of n8n workflows. Use it to see how others wire a given app before you build.
- [Awesome n8n templates](https://github.com/enescingoz/awesome-n8n-templates) - Ready-to-import templates grouped by app (Gmail, Telegram, Slack and more). Good starting points; review every node before production.

## Claude and Claude Code

- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic's agentic coding tool for the terminal. The issue tracker is the best place to follow what changes release to release.
- [Agent Skills](https://github.com/anthropics/skills) - Anthropic's public skills: packaged instructions, scripts and resources an agent loads on demand. Read these before writing your own.
- [Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) - Official notebooks for tool use, retrieval, vision and agents. The quickest route from idea to a working pattern.
- [Claude Agent SDK for Python](https://github.com/anthropics/claude-agent-sdk-python) - Build your own agents on the same harness as Claude Code: tools, permissions, sessions.
- [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) - Run Claude Code in pull requests and issues. Useful for automated reviews and small fixes in CI.
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) - Community list of commands, hooks, workflows and tools for Claude Code.
- [Agents and plugins for Claude Code](https://github.com/wshobson/agents) - A large library of subagents, skills and commands, organised by domain. Cherry-pick rather than install everything.

## Model Context Protocol (MCP)

- [MCP reference servers](https://github.com/modelcontextprotocol/servers) - The reference implementations (filesystem, git, fetch and more). Study these before writing a server.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Official SDK to build MCP servers and clients in Python. A small server takes minutes.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Gives an agent a real browser through accessibility snapshots instead of screenshots. Reliable for form and page automation.
- [Awesome MCP servers](https://github.com/punkpeye/awesome-mcp-servers) - The broadest directory of community MCP servers. Check maintenance and permissions before connecting one to real data.
- [X MCP](https://github.com/CancelYourSaas/x-mcp) - MIT-licensed MCP server that finds X posts and reply opportunities, drafts replies, schedules posts and publishes through a Chrome extension in your own browser. Pick it when an agent should help run an X account without storing your password.

## Agent frameworks

- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful, graph-based agents with checkpoints and human-in-the-loop. Our pick when an agent needs explicit control flow.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent crews with simple Python. Quick to prototype a team of specialised agents.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight primitives for agents, handoffs and guardrails. Clean code, easy to read end to end.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe agents with validated structured output. Great when downstream systems need exact data shapes.

## Visual AI app builders

- [Dify](https://github.com/langgenius/dify) - Agentic workflows, RAG pipelines and app hosting in one platform. Strong for internal AI assistants with an admin UI.
- [Langflow](https://github.com/langflow-ai/langflow) - Visual builder for agents and flows that exports to an API. Good for teams that design visually and deploy as services.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - All-in-one private AI workspace: documents, agents, any model. A quick win for a private company assistant.

## Browser and web data

- [Browser Use](https://github.com/browser-use/browser-use) - Lets agents drive a real browser to complete tasks on sites without APIs.
- [Firecrawl](https://github.com/firecrawl/firecrawl) - Turns websites into clean, LLM-ready markdown and structured data. Note the AGPL license for self-hosting.
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open-source, fast crawler built for LLM extraction. A strong self-hosted option for scraping pipelines.

## Memory and knowledge

- [Mem0](https://github.com/mem0ai/mem0) - Drop-in memory layer for agents and assistants. Useful when an agent must remember users across sessions.
- [Graphiti](https://github.com/getzep/graphiti) - Real-time knowledge graphs for agents, with time-aware facts. Pick it when relationships between facts matter.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Document parsing, indexing and retrieval. Mature choice for RAG over business documents.

## Durable execution and orchestration

- [Temporal](https://github.com/temporalio/temporal) - Durable execution: workflows that survive crashes and resume exactly where they stopped. The reference for mission-critical processes.
- [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) - Durable background jobs and AI agents in TypeScript, with retries and long runs. Pleasant developer experience.
- [Inngest](https://github.com/inngest/inngest) - Event-driven step functions with built-in retries and concurrency control. Good fit for serverless stacks.

## Local and self-hosted models

- [Ollama](https://github.com/ollama/ollama) - Run open models locally with one command and an OpenAI-compatible API. The default for private prototypes.
- [Open WebUI](https://github.com/open-webui/open-webui) - Self-hosted chat interface for Ollama and OpenAI-compatible APIs. Gives a team a private ChatGPT-style front end.

## Gateways, observability and testing

- [LiteLLM](https://github.com/BerriAI/litellm) - One OpenAI-compatible gateway for 100+ model APIs, with budgets and fallbacks. Avoids vendor lock-in in your automations.
- [Langfuse](https://github.com/langfuse/langfuse) - Tracing, evaluations and prompt management for LLM apps. You cannot improve an agent you cannot observe.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Test prompts, agents and RAG with assertions, plus red-teaming. Put it in CI before shipping prompt changes.
- [E2B](https://github.com/e2b-dev/E2B) - Secure cloud sandboxes for agents that run code. The safe way to let an agent execute what it writes.

## Data backends for automations

- [NocoDB](https://github.com/nocodb/nocodb) - Self-hostable Airtable alternative on top of your own database. A friendly table UI for data your workflows produce.

## How to choose

| You need | Start with |
|---|---|
| Visual automations you own and self-host | n8n |
| An AI assistant that edits your workflows | n8n MCP + Claude Code |
| An agent with explicit steps and human approval | LangGraph |
| Data from websites without APIs | Firecrawl or Crawl4AI, then Browser Use |
| Processes that must never lose state | Temporal |
| Private models on your own machine | Ollama + Open WebUI |
| To see why an agent failed | Langfuse |

A rule we apply on every client project: **agents draft, people approve** anything that sends, pays or publishes. Most of the tools above support a human approval step; use it.

## Contributing

Suggestions are welcome. Open an issue or a pull request with the repository link and one line on when you would use it. We only list maintained, open-source projects that we would recommend to a client.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the curators have waived all copyright to this list. Each listed project keeps its own license and belongs to its authors.

---

<sub>Built by **Becreative LTD** · [Portfolio](https://becreativeltd.github.io) · [All projects](https://github.com/BecreativeLTD) · [PURIST](https://www.purist.online)</sub>

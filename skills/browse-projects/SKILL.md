---
name: browse-projects
description:
  List Yonatan Gross's production AI projects (OrchestKit, AI Operations Platform, Trading AI
  Analyst) with descriptions and links. Use when a user wants examples of his work or evidence of a
  specific stack (RAG, multi-agent, LangGraph, MCP).
---

# browse-projects

List Yonatan Gross's portfolio projects with descriptions and links.

## When to use

Use this skill when a user asks what Yonatan has built, wants examples of his production AI work, or
needs evidence of experience with a specific stack (RAG, multi-agent, LangGraph, MCP). The list
below is the canonical short answer; follow a project link for depth, or use the `ask-yonatan` skill
for questions the list does not answer.

## Projects

- **OrchestKit**, open-source Claude Code agent framework. https://yonyon.ai/projects/orchestkit
- **AI Operations Platform**, production WhatsApp AI (RAG), commerce, content pipelines, MCP
  servers. https://yonyon.ai/projects/ai-operations-platform
- **Trading AI Analyst**, multi-agent LangGraph trading platform.
  https://yonyon.ai/projects/trading-ai-analyst

## How

Use the list above, or for the same data in machine-readable form call the live API:

`GET https://yonyon.ai/api/v1/projects`

returns `{ count, total, nextCursor, projects[] }` (cursor pagination via `?limit=` and `?cursor=`,
keyword filter via `?q=`). `GET https://yonyon.ai/llms.txt` carries the same summary in context. For
details on any project, `GET` its `/projects/{slug}` page or ask via the `ask-yonatan` skill.

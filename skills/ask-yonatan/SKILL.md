---
name: ask-yonatan
description:
  Ask questions about Yonatan Gross, his work, projects, services, availability, and fit for a piece
  of work, and get an answer grounded in his portfolio. Use when a user asks about Yonatan or
  yonyon.ai specifically and the answer is not already in /llms.txt.
---

# ask-yonatan

Ask questions about Yonatan Gross and get an answer from an AI assistant grounded in his portfolio
content.

## When to use

Use this skill when a user asks about Yonatan Gross or yonyon.ai specifically, his skills, projects,
services, availability, or whether he is a fit for a piece of work, and the answer is not already in
`https://yonyon.ai/llms.txt`. Do not use it for questions unrelated to Yonatan's professional work;
it will decline.

## Endpoint (use this one)

`POST https://yonyon.ai/ask`, the NLWeb query endpoint, built for server-side agents. **No `Origin`
header required**, no auth.

Request (`Content-Type: application/json`):

```json
{ "query": "What has Yonatan built with LangGraph?" }
```

- `query`: 2000 characters or fewer.

Response: JSON with the answer plus `_meta { response_type, version }`. Send
`Accept: text/event-stream` (or `{"prefer":{"streaming":true}}`) for Server-Sent Events (`start` /
`result` / `complete`) instead.

```bash
curl -s https://yonyon.ai/ask \
  -H 'content-type: application/json' \
  -d '{"query":"Summarize Yonatan in one line."}'
```

## Multi-turn (browser only)

`POST https://yonyon.ai/api/chat` streams a multi-turn conversation
(`{"messages":[{"role":"user","content":"..."}]}`, up to 20 turns, each `content` 2000 characters
or fewer). It is **CSRF-guarded**: it requires a browser `Origin` header matching the site and
returns **403** without one, so a server-side agent should use `POST /ask` above instead.

## Auth and limits

None. Both endpoints are public and rate-limited to 10 requests per IP per minute (responses carry
`RateLimit-*` and `X-RateLimit-*` headers; honor `Retry-After` on a 429).

## Related

- `browse-projects` skill in this repository, for the list of production projects.
- MCP Streamable HTTP server at `https://yonyon.ai/api/mcp` (tool `ask_yonatan`).

# MCP refresher Project: Research Server + Multi-Server Chatbot

This repo implements a minimal but realistic **Model Context Protocol (MCP)** setup:

- A **Research MCP Server** exposing tools (and later resources + prompts) to search arXiv and persist results locally.
- An **MCP Chatbot Host** that connects to **one or many MCP servers** over **stdio** (local) and shows how to route tool calls.
- A workflow for testing with **MCP Inspector**.
- A short path to extending into **resources** and **prompt templates**.

> Core idea: *models are only as good as the context you provide*. MCP standardizes how LLM apps connect to tools and data sources so you don’t rebuild NxM integrations repeatedly. 

---
![](/mcp2.png)

## What is MCP?

**MCP (Model Context Protocol)** is an open protocol that standardizes how an AI application (a “host”) connects to external **tools** and **data sources** (via “servers”). 

### The NxM problem MCP solves

Without MCP, every model/app integration is custom:

- **N models/apps × M data sources** ⇒ **N×M** integrations

With MCP, each app speaks MCP once, and each data source is wrapped once:

- **N apps + M servers** ⇒ **N+M** integrations

---

## Architecture (Host → Client → Server)

MCP uses a client-server design:

- **Host**: LLM application (e.g., Claude Desktop / your chatbot). Stores connections.
- **Client**: Maintains a **1:1 connection** to a server.
- **Server**: Lightweight program that exposes **tools/resources/prompts**. 

```mermaid
flowchart LR
  Host["Host (LLM App)"] --> Client1["Client (1:1)"] --> S1["MCP Server: Research"]
  Host --> Client2["Client (1:1)"] --> S2["MCP Server: Fetch"]
  Host --> Client3["Client (1:1)"] --> S3["MCP Server: Filesystem"]
```

---

## MCP primitives used in this project

### 1) Tools (invokable functions)

Tools are functions the **client can call** (similar to “POST / action”). Examples: search, create/update records, send messages. 

### 2) Resources (read-only context)

Resources are **read-only** data exposed by the server (similar to “GET / data”): files, records, API responses, PDFs, etc. 

### 3) Prompt templates (server-side prompt engineering)

Prompts are **predefined templates** shipped by the server so users don’t have to write (or guess) optimal prompts. 

---

## Implementation (pseudocode-first)

### A) Research MCP Server (FastMCP)

The notebook’s server uses `FastMCP` and registers tools with decorators.

#### Pseudocode

```text
Initialize server = FastMCP("research")

Define TOOL search_papers(topic, max_results=5):
  results = arxiv.search(topic, max_results)
  ensure folder papers/<topic> exists
  write metadata to papers/<topic>/papers_info.json
  return list of arxiv_ids (or titles)

Define TOOL extract_info(paper_id):
  load papers/<topic>/papers_info.json (or a global store)
  find matching paper by id
  return a compact JSON payload (title, authors, summary, url)

if __main__:
  server.run(transport="stdio")   # local development
```

#### Concrete code shape (from notebook)

- `mcp = FastMCP("research")`
- `@mcp.tool()` decorators for `search_papers(...)` and other helpers. 

Key engineering choices:

- **Persist results to disk** so later resources/prompts can read them.
- Keep outputs **JSON-friendly** (LLMs + UIs consume it easily).
- Use **stdio** locally; add SSE later for remote deployment. 

---

### B) Single-server chatbot (one client session)

This is the minimal “host app” pattern:

#### Pseudocode

```text
Create Anthropic client
Create MCP stdio connection to ONE server
Initialize ClientSession
List tools from session and store them

loop:
  read user query
  send query + tool schemas to LLM
  if LLM requests a tool:
     call tool via MCP session
     append tool result back into conversation
  print final assistant response
```

This maps directly to the notebook’s first `mcp_chatbot.py` version using:

- `stdio_client(...)`
- `ClientSession(...)`
- `session.list_tools()` / `session.call_tool(...)` 

---

### C) Multi-server chatbot (N servers, N clients)

To connect to multiple servers, you need to:

1. Maintain **multiple sessions**
2. Maintain a mapping: **tool_name → session**
3. Cleanly close all async context managers

The notebook uses an `AsyncExitStack` to manage many stdio sessions safely.

#### Pseudocode

```text
Load servers.json
exit_stack = AsyncExitStack()

for each server in config:
  connect via stdio_client(command, args)
  session = ClientSession(transport)
  await session.initialize()
  tools = await session.list_tools()
  for tool in tools:
      tool_to_session[tool.name] = session

loop:
  send tools list to LLM
  if tool_call:
     session = tool_to_session[tool_name]
     result = await session.call_tool(tool_name, args)
     feed result back to LLM
```

---

## Transports (local vs remote)

MCP supports multiple transports. In the provided lessons:

- **stdio**: client launches server as a subprocess; messages over stdin/stdout (best for local). 
- **HTTP + SSE**: remote, stateful connection with server-sent events. 
- **Streamable HTTP**: newer option to support both stateful and stateless patterns (ecosystem support may vary). 

---

## Extending: Resources + Prompt templates

### Resources

Resources let you expose read-only data like:

- `papers://folders` → list available topics
- `papers://topic/{topic}` → return the saved `papers_info.json` content

Pseudocode:

```text
@mcp.resource("papers://folders", mime="application/json"):
  return list_directories("papers/")

@mcp.resource("papers://topic/{topic}", mime="application/json"):
  return read_file(f"papers/{topic}/papers_info.json")
```

### Prompts

A prompt template can ship a “battle-tested” prompt to search and summarize papers:

```text
@mcp.prompt(name="generate_search_prompt"):
  return [
    {"role":"system","content":"...how to search + summarize..."},
    {"role":"user","content": f"Search {topic}, return {n} papers, produce a markdown brief"}
  ]
```

---

## Correctness notes (avoid common confusion)

- MCP **does not magically add capabilities**; it standardizes how you connect context/tools. You can do everything without MCP, but you’ll rebuild integrations repeatedly. 
- A server is often a **wrapper/gateway on top of existing APIs** (GitHub, Drive, Asana, SQLite). 
- Keep train/test of ideas consistent: if your chatbot uses **top-k** aggregation, don’t evaluate with **max** (same principle: align what you do with what you measure).

---

## Resources

- DeepLearning.AI MCP course playlist:https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/

---
## Author

**Pankaj Somkuwar** - AI Engineer / AI Product Manager / AI Solutions Architect

- LinkedIn: [Pankaj Somkuwar](https://www.linkedin.com/in/pankaj-somkuwar/)
- GitHub: [@Pankaj-Leo](https://github.com/Pankaj-Leo)
- Website: [Pankaj Somkuwar](https://www.pankajsomkuwarai.com)
- Email: [pankaj.som1610@gmail.com](mailto:pankaj.som1610@gmail.com)

# Elixir Claude Agents

AI agents built from scratch in plain Elixir, on the
[Anthropic Messages API](https://docs.claude.com/en/api/messages).

An agent is an LLM running in a loop: think, act with a tool, observe the
result, and repeat until it can give a final answer. This project builds that
loop and everything around it in eight small modules, with no agent framework.
Each module is a script you can run and read in a few minutes. It ends in a
research-assistant capstone with a streaming web UI.

## What's inside

| Module | Script | What it shows |
|---|---|---|
| 1. Your first agent | `scripts/01_hello_agent.exs` | `ToolCallingAgent`: Claude's native JSON tool calling, driven in a loop until it calls `final_answer` |
| 2. Custom tools | `scripts/02_custom_tools.exs` | `use ElxAgentTutorial.Tool`: name, description, typed inputs and code. Adds a live weather tool |
| 3. Agent types | `scripts/03_agent_types.exs` | `ToolCallingAgent` vs `CodeAgent` on the same task. The code agent writes Elixir that calls tools as functions |
| 4. RAG agent | `scripts/04_rag_agent.exs` | A knowledge-base tool: local embeddings with Bumblebee (`all-MiniLM-L6-v2`) and cosine search in Nx, no vector database |
| 5. Multi-agent | `scripts/05_multi_agent.exs` | A manager agent that delegates to a worker agent wrapped as a tool |
| 6. MCP tools | `scripts/06_mcp_tools.exs` | A hand-written MCP client and server over stdio. The agent loads tools from another process |
| 7. Web UI | `scripts/07_web_app.exs` | A Plug app on Bandit that streams every agent step to the browser over server-sent events |
| 8. Observability | `scripts/08_observability.exs` | Step callbacks, the structured step transcript, and `:telemetry` events for token and cost totals |
| Capstone | `capstone/agent.exs`, `capstone/app.exs` | A research assistant that combines web search, page visits and the knowledge base, and cites its sources |

## How the code agent stays safe

`CodeAgent` asks the model for a snippet of Elixir and evaluates it with
`Code.eval_string/2`, with every tool bound as a local function. Two guards
run first:

- **Module allowlist.** The parsed AST is checked before anything runs. Code
  that references a module outside `:allowed_modules` is rejected without being
  evaluated.
- **Timeout.** Evaluation runs in a supervised `Task` with `:eval_timeout_ms`
  (60 seconds by default, because a tool inside the snippet can make its own
  network call), so an infinite loop can't hang the agent.

The code still runs in the same BEAM process as the app. That's fine for a
tutorial. For untrusted input, run it in an isolated OS process or container.

## Running it

Requirements: Elixir 1.18+ and an
[Anthropic API key](https://console.anthropic.com/).

```sh
git clone https://github.com/normanargueta/elixir-claude-agents.git
cd elixir-claude-agents
cp .env.example .env        # then paste your key into .env
mix deps.get
mix run scripts/01_hello_agent.exs
```

`.env` is git-ignored, and real environment variables override it.

Notes:

- Module 4 and the capstone download the embedding model from the Hugging
  Face Hub on first run (about 90 MB, cached after that). EXLA also downloads
  a native binary the first time it compiles.
- Web search uses Anthropic's server-side web search tool, so there's no
  separate search API key. The weather tool uses the free
  [Open-Meteo](https://open-meteo.com/) API.
- Each run makes real API calls and costs tokens. Module 8 prints the totals.

### The capstone

```sh
# One question from the terminal
mix run capstone/agent.exs "What is the Pro plan's monthly event quota?"

# Or the web UI, at http://127.0.0.1:4000
mix run capstone/app.exs
```

The knowledge base is the markdown in `priv/data/`: three internal docs for a
fictional company, Northwind Analytics. The agent searches them for company
questions and the web for everything else, and ends each answer with the
sources it used.

## Layout

```
lib/elx_agent_tutorial/
  model.ex                 the one place the LLM lives: Messages API via Req, token usage and cost
  tool.ex                  tool definition and the `use` macro
  step.ex                  one step of an agent run
  tool_calling_agent.ex    JSON tool-calling agent loop
  code_agent.ex            Elixir-writing agent with AST allowlist and timeout
  tools/                   web_search, visit_webpage, weather, knowledge_base
  mcp/client.ex            MCP client: spawn a server, handshake, expose its tools
  mcp/server.ex            minimal MCP server over stdio
  web/router.ex            Plug router with server-sent event streaming
  telemetry.ex             step logger and running token totals
  capstone.ex              the research assistant agent
scripts/                   one runnable script per module
capstone/                  CLI and web entry points for the capstone
priv/data/                 knowledge-base documents
```

## Stack

Elixir, [Req](https://hexdocs.pm/req), [Bumblebee](https://hexdocs.pm/bumblebee),
[Nx](https://hexdocs.pm/nx) with [EXLA](https://hexdocs.pm/exla),
[Plug](https://hexdocs.pm/plug), [Bandit](https://hexdocs.pm/bandit),
[`:telemetry`](https://hexdocs.pm/telemetry).

# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 — `glossary_search_glossary`
- STEP 2 [tool call] — `glossary_search_glossary({'query': 'homework levels'})`
- STEP 3 [tool call] — `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 [tool call] — `aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning'})`
- Observations and questions —
  - **Unified MCP client across three deployment and transport patterns**: Using `MCPToolset(Client(transport, mode="legacy")).prefixed(name)` in `app/mcp_agent.py`, the exact same client code connected to (1) a self-built local `stdio` subprocess (`glossary` via `uv run python -m app.mcp_server`), (2) a version-pinned published `stdio` package (`fetch` via `uvx mcp-server-fetch==2026.11.11 --no-readability-js`), and (3) a remote Streamable HTTP server (`aws` at `https://knowledge-mcp.global.api.aws`). Unlike `app/agent.py`, which registers Python functions directly in-process (`search_materials`), `app/mcp_server.py` communicates over `stdio` JSON-RPC (so printing debug output to `stdout` in `stdio` mode would corrupt protocol frames).
  - **Schema preservation & tool namespacing (including double prefixing)**: Function docstrings and type hints in `app/tools.py` are transmitted over MCP `tools/list` in the same form as in-process function tools (`Arguments: {"query": {"title": "Query", "type": "string"}}`). Prefixing each toolset with the config key avoids name collisions across servers—which also explains why AWS tools appear as `aws_aws___search_documentation` (the config key `aws_` prepended to the remote server's existing `aws___` prefix).
  - **Tool-count growth ("harness tax") & tool selection**: Across STEP 1–4 (`AIE_MODEL=gemini-3.1-flash-lite`), visible tools grew from `1` → `2` → `7`, and total `[usage]` input tokens grew from `621` (STEP 2) → `2,142` (STEP 3, including the fetched page) → `6,771` (STEP 4, largely due to the 5 detailed AWS tool schemas and returned documentation chunks), all in `2` model responses per query. Even with both `fetch_fetch` and 5 AWS tools available in STEP 4, the model accurately selected `aws_aws___search_documentation` instead of `fetch_fetch`.
  - **External server trust & data-egress boundaries**: Adding external servers in `app/mcp_servers.json` executes or sends queries outside the local process. For `fetch`, pinning the version (`==2026.11.11`) avoids unexpected upstream changes, and its defaults (`robots.txt` check observed in the STEP 3 trace before the `GET` request, plus blocking private IPs unless `--allow-private-ips` is set) limit SSRF risk. For remote HTTP servers like `aws`, server code cannot be inspected locally and search queries leave the local environment, so provider authenticity must be verified and secrets/PII must never be passed in queries.
  - **Open question**: When many MCP servers are configured at once (e.g., dozens of tools with verbose descriptions like AWS Knowledge's `read_documentation` and `get_regional_availability`), what patterns (such as tool search/deferred loading or per-task server filtering) best contain per-turn token overhead without hurting tool-routing accuracy?

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted (Basic / Implementation / Advanced) — Basic
- What you did —
  - Kept `app/mcp_servers.json` (with `glossary`, `fetch`, and `aws`) and `app/mcp_agent.py` unchanged.
  - Added `server.tool()(tools.get_lecture_summary)` beneath `# TODO(Basic homework): expose get_lecture_summary as well` in `app/mcp_server.py`.
  - Verified tool discovery with `uv run python -m app.mcp_agent --list-tools`, tested end-to-end execution with `uv run --env-file .env python -m app.mcp_agent --trace "What will we learn in Lecture 02?"`, and ran the test suite with `uv run pytest -q`.
- Results —
  - **Dynamic tool discovery (`--list-tools`)**: `Tools visible to the model` increased from `7` to `8`, and `[glossary_get_lecture_summary]` appeared automatically with its docstring (`Return key points from the specified session (an integer starting at 1)...`) and schema (`Arguments: {"lecture": {"title": "Lecture", "type": "integer"}}`).
  - **End-to-end trace (`gemini-3.1-flash-lite`)**: The agent selected `glossary_get_lecture_summary({'lecture': 2})`, retrieved the key points from `data/lectures/02.md`, accurately summarized Lecture 02 (pretraining vs. fine-tuning, SFT, PEFT/LoRA, QLoRA, overfitting, and the Colab LoRA exercise), and ended with `(Lecture 02)` in `2` model responses (`5,784` input tokens / `260` output tokens).
  - **Test suite (`uv run pytest -q`)**: All `21 passed` without an API key or external network calls; `tests/test_mcp_server.py` isolates the local server via `_glossary_only_config(tmp_path)` and `TestModel`, and uses subset assertion (`GLOSSARY_TOOL in offered`) so adding `get_lecture_summary` and external servers in `app/mcp_servers.json` does not break existing tests.

```text
$ uv run --env-file .env python -m app.mcp_agent --trace "What will we learn in Lecture 02?"
[server] glossary: starting with command (uv run python -m app.mcp_server)
[server] fetch: starting with command (uvx mcp-server-fetch==2026.11.11 --no-readability-js)
[server] aws: connecting to URL (https://knowledge-mcp.global.api.aws)
[model] gemini-3.1-flash-lite
[tools] MCP servers (app/mcp_servers.json)
...
--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # Lecture 02 Fine-Tuning and LoRA

## Aims

- Understand the difference between pretraining and fine-tuning, and when fi…
[usage] input 5,784 tokens / output 260 tokens / model responses 2
```

- Observations and questions —
  - **Server-side extensibility without touching the client**: `app/mcp_agent.py` already included `- Use get_lecture_summary when asked about the contents of a lecture.` in `INSTRUCTIONS`, yet the tool was unavailable until exposed by `app/mcp_server.py`. Because the agent queries MCP `tools/list` on startup, exposing the tool on the server immediately activated it across any compliant MCP client without modifying client code.
  - **Deterministic MCP protocol testing**: `tests/test_mcp_server.py` spawns the real `stdio` `app.mcp_server` subprocess and pairs it with Pydantic AI's `TestModel`, verifying MCP serialization and tool routing offline while skipping external servers (`fetch`, `aws`) in tests.
  - **Question**: In `app/mcp_server.py`, `get_lecture_summary` returns an informative message via `return` when a lecture file is missing (e.g., Lecture 99), whereas raising an exception surfaces as an MCP tool error (`[tool error]`). How does handling invalid inputs via descriptive `return` messages compare in recovery reliability against MCP error responses across different models?

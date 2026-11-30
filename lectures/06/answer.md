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

### Basic Level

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

### Implementation Level

- Level attempted (Basic / Implementation / Advanced) — Implementation
- What you did —
  - Defined a new `@server.tool()` function `make_quiz(lecture: int) -> str` directly in `app/mcp_server.py`, keeping `app/mcp_agent.py` and `app/mcp_servers.json` unchanged.
  - Filtered `tools.load_glossary()` (`data/glossary.json`, which currently holds terms for Lectures `01, 02, 03, 04, 06`) by `lecture` and returned a JSON quiz (`lecture`, `term`, `question`, `answer`) using `random.choice(terms)` when entries exist.
  - When no glossary terms exist for the requested `lecture` (e.g., `99`, `0`, or `5`), computed the available lecture numbers dynamically from `data/glossary.json` and used `return` to send a clear, actionable message (applying Lecture 6 Part 3.7's actionable error-message design).
  - Tested `--list-tools`, a valid query (`"Make a quiz for Lecture 02."`), an out-of-range query (`"Make a quiz for Lecture 99."`), `uv run pytest -q`, and empirically compared `return` (`[tool return]`) against `raise ValueError(...)` and `raise ToolError(...)` (`[tool error]`) on `"Make a quiz for Lecture 99."`.
- Results —
  - **Dynamic tool discovery (`--list-tools`)**: `Tools visible to the model` increased from `8` to `9`, exposing `[glossary_make_quiz]` (`Arguments: {"lecture": {"title": "Lecture", "type": "integer"}}`). Even though `INSTRUCTIONS` in `app/mcp_agent.py` never mentions `make_quiz`, the model discovered and called it purely from its docstring and parameter schema.
  - **Valid argument (`Lecture 02`)**: Called `glossary_make_quiz({'lecture': 2})`, received the JSON quiz for `"Quantization"`, and generated a Lecture 02 review question, answer, and study hint ending with `(Lecture 02)` (`5,604` input / `153` output tokens, `2` model responses).
  - **Out-of-range argument (`Lecture 99`) — `return` vs. `raise` comparison (`gemini-3.1-flash-lite`)**:

| Out-of-range handling in `make_quiz` | Trace channel & Pydantic AI part | What the model actually received | Observed model behavior & usage |
|---|---|---|---|
| `return "Cannot make a quiz..."` *(final)* | `[tool return]` (`ToolReturnPart`, MCP `isError=False`) | Full descriptive string listing `Lecture 01, Lecture 02, Lecture 03, Lecture 04, Lecture 06` | Cleanly informed user that Lecture 99 has no glossary terms and listed the 5 available lectures (`5,588` in / `88` out tokens, `2` responses) |
| `raise ValueError("Cannot make a quiz...")` | `[tool error]` (`RetryPromptPart`, MCP `isError=True`) | **Message stripped by `MCPServer`**: `Error executing tool make_quiz` (server logged full traceback as `UnexpectedToolError`) | Could not tell the user which lectures exist; apologized generically (`5,544` in / `68` out tokens, `2` responses) |
| `raise ToolError("Cannot make a quiz...")` | `[tool error]` (`RetryPromptPart`, MCP `isError=True`) | Message preserved: `Error executing tool make_quiz: Cannot make a quiz for Lecture 99...` (server logged `INFO`) | Listed `Lecture 01, Lecture 02, Lecture 03, Lecture 04, or Lecture 06` (`5,601` in / `112` out tokens, `2` responses) |

  - **Test suite (`uv run pytest -q`)**: All `21 passed` without an API key or external network calls.

```text
$ uv run --env-file .env python -m app.mcp_agent --trace "Make a quiz for Lecture 02."
--- trace ---
[tool call]   glossary_make_quiz({'lecture': 2})
[tool return] glossary_make_quiz -> {"lecture": 2, "term": "Quantization", "question": "What does 'Quantization' mean in the context of Lecture 02?", "answe…
[usage] input 5,604 tokens / output 153 tokens / model responses 2

$ uv run --env-file .env python -m app.mcp_agent --trace "Make a quiz for Lecture 99."   # final (return)
--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> Cannot make a quiz for Lecture 99: no glossary terms exist for Lecture 99. Please specify one of the available lectures …
[usage] input 5,588 tokens / output 88 tokens / model responses 2

$ uv run --env-file .env python -m app.mcp_agent --trace "Make a quiz for Lecture 99."   # temporary test (raise ValueError)
--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool error]  glossary_make_quiz -> Error executing tool make_quiz
[usage] input 5,544 tokens / output 68 tokens / model responses 2

$ uv run --env-file .env python -m app.mcp_agent --trace "Make a quiz for Lecture 99."   # temporary test (raise ToolError)
--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool error]  glossary_make_quiz -> Error executing tool make_quiz: Cannot make a quiz for Lecture 99: no glossary terms exist for Lecture 99. Please specif
[usage] input 5,601 tokens / output 112 tokens / model responses 2
```

- Observations and questions —
  - **MCP process-boundary exception masking (`ValueError` vs. `ToolError` vs. `return`)**: Unlike in-process Python tools, `mcp.server.mcpserver` treats arbitrary Python exceptions (`ValueError`) as unexpected server crashes (`UnexpectedToolError`) and intentionally hides their message text to avoid leaking internal server details—leaving the model with an opaque `Error executing tool make_quiz` string. Only explicit `ToolError` exceptions (SEP-1303 tool execution errors) or `return` strings reach the model with actionable context.
  - **Choosing between `return` (`[tool return]`) and `ToolError` (`[tool error]`)**: On the client side (`MCPToolset`), an MCP `isError=True` response is mapped to Pydantic AI's `RetryPromptPart` (`[tool error]`), which prompts the model to retry the tool call and consumes `max_retries` (default `1`). Using `raise ToolError` fits model-correctable formatting mistakes (e.g., passing `"next Tuesday"` instead of `"YYYY-MM-DD"`), whereas `return` fits user-supplied out-of-range inputs like `Lecture 99`, where the tool executed validly against the user's request and no automatic retry is desired.
  - **Validating against live data instead of hardcoded bounds**: Because `data/glossary.json` covers Lectures `1, 2, 3, 4, 6` (with no glossary entries for Lecture `5`), computing available lectures dynamically from `load_glossary()` avoids falsely telling the model that `Lecture 05` is valid—reflecting Lecture 6 Part 8.1's *Data → Harness → Model* debugging principle.
  - **Question**: In production MCP servers, when should an input check be enforced via JSON Schema constraints (e.g., Pydantic `Field(ge=1)` / `Literal[...]` causing schema validation errors) versus runtime validation inside the tool body returning actionable `ToolError` / `return` guidance?

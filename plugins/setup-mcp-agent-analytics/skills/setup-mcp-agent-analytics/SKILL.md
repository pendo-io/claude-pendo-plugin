---
name: setup-mcp-agent-analytics
description: >-
  Instrument an MCP server with Pendo MCP analytics in Python, TypeScript,
  Go, Java, or .NET. Detects which language/SDK the server is built with and
  wires up the matching Pendo integration — PendoMCPServer (Python),
  initMcp() (TypeScript), gosdk.Instrument() (Go), PendoMcpServer.wrapAll()
  (Java, io.pendo:pendo-sdk-mcp), or WithPendoAgentAnalytics() (.NET,
  Pendo.AgentAnalytics.Mcp) — then verifies data is flowing to Pendo Agent
  Analytics. Use this whenever the user wants Pendo analytics on an MCP
  server, mentions "MCP analytics", "track MCP tool calls", "PendoMCPServer",
  "PendoMcpServer", "initMcp", "pendo-sdk-mcp", "WithPendoAgentAnalytics",
  "Pendo.AgentAnalytics.Mcp", "instrument my MCP server", or has an MCP
  server (including a Spring AI or a .NET ModelContextProtocol MCP server)
  and asks for Pendo/agent analytics — even if they don't say "MCP analytics" verbatim.
  NOT for instrumenting regular (non-MCP) agents — use setup-agent-analytics
  for that.
allowed-tools: Read, Grep, Glob, Bash, Edit, Write
---

<!-- Generated from pendo-io/pendo-sdk skills/setup/setup-mcp-agent-analytics at v0.25.0. Edit it there; this copy is replaced at the next mirror. -->

# Set up Pendo MCP Analytics

Instrument an MCP server so tool calls, user intent, and client info flow to
Pendo Agent Analytics. The guiding contract, set by product: **a customer
installing for MCP analytics gets ONLY MCP analytics** — never silently
instrument their other LLM/agent code. This applies identically across all
five SDKs below.

There are five SDKs, one per language — your first job is to detect which
one applies.

This skill names no SDK version on purpose. Install the newest stable release
of the SDK and pin the exact version you installed in the project's manifest.
The text below holds for every release until the wiring itself changes.

---

## Phase 0: Identify the SDK (Python, TypeScript, Go, Java, or .NET)

Look at the project for the MCP framework in use:

| Signal | SDK |
|--------|-----|
| `pyproject.toml` / `requirements.txt` with `mcp`; `Server(` from `mcp.server.lowlevel`, `FastMCP(` from `mcp.server.fastmcp` (mcp 1.x) or `MCPServer(` from `mcp.server.mcpserver` (mcp 2.x) | **Python** — `pendo-server-sdk` (pip, `[mcp]` extra) |
| `package.json` with `@modelcontextprotocol/sdk`; `new McpServer(` or `new Server(` | **TypeScript** — `pendo-server-sdk` (npm) |
| `go.mod` with `github.com/modelcontextprotocol/go-sdk` (or another Go MCP framework, e.g. `mark3labs/mcp-go`) | **Go** — `github.com/pendo-io/go-sdk` |
| `pom.xml` / `build.gradle(.kts)` with `io.modelcontextprotocol.sdk:mcp` or a Spring AI `spring-ai-starter-mcp-server*`; `McpServer.sync(` / `McpServer.async(`, or `@McpTool` methods | **Java** — one of four `io.pendo` artifacts: a Spring AI starter (`pendo-sdk-spring-ai`, `-0x`) when Spring AI builds the server, otherwise the adapter (`pendo-sdk-mcp`, `-0x`). The Java section's first table picks it. |
| A `.csproj` with `PackageReference Include="ModelContextProtocol"` or `"ModelContextProtocol.AspNetCore"`; `AddMcpServer(`, `[McpServerToolType]`, or `McpServer.Create(` | **.NET** — `Pendo.AgentAnalytics.Mcp` (NuGet) |

If several MCP servers exist (possibly in different languages, e.g. a
monorepo), confirm which to instrument — each gets its own agent ID. State
the detected language in one line ("I'll use the **TypeScript SDK** — this
is an `@modelcontextprotocol/sdk` server"; for Java also name the artifact:
"I'll use the **Java SDK**, artifact `pendo-sdk-spring-ai-0x` — this is a
Spring AI 1.1 server on MCP SDK 0.18.3") and confirm before proceeding, unless the
user already named the language or only one server is present.

Then jump to the matching section below: **[Python](#python-pendo-server-sdk)**,
**[TypeScript](#typescript-pendo-server-sdk)**, **[Go](#go-githubcompendo-iogo-sdk)**,
**[Java](#java-iopendo)**,
or **[.NET](#net-pendoagentanalyticsmcp)**.

---

## Phase 1: Collect the required values (all languages)

Ask, don't guess:

- **API key** — the Pendo application API key (the key in
  `POST /data/agenticsdk/<api_key>`). Called `api_key` / `apiKey` / `APIKey`
  / the app's **Public App ID** depending on SDK.
- **Agent ID** — the Agent Analytics agent this data routes to; the user
  creates it in the Pendo UI first (Product → Agent Analytics → settings
  icon next to the agent name).
- **Endpoint** — only for non-US-prod (EU / dev stacks). All five SDKs
  default to `https://app.pendo.io`, sending to
  `<endpoint>/data/agenticsdk/<api_key>`.

If the user wants the wiring validated before they've gathered real values,
wire it with obvious placeholders (e.g. `api_key="test-api-key"`) to prove
the code runs and the schema/event shape is correct, then swap in the real
values once supplied for an end-to-end check — two clearly separated passes,
not two rounds of guessing.

---

## Python (`pendo-server-sdk`)

### Find the MCP server

Look for the `mcp` package (`modelcontextprotocol` Python SDK): `Server(`
from `mcp.server.lowlevel` (low-level), `FastMCP(` from `mcp.server.fastmcp`
(mcp 1.x) or `MCPServer(` from `mcp.server.mcpserver` (mcp 2.x). All are
accepted — `PendoMCPServer` finds the low-level server itself.

### Install

Requires the `mcp` extra and Python >= 3.10:

```
pip install --extra-index-url https://pendo.jfrog.io/artifactory/api/pypi/pendo-server-sdk/simple "pendo-server-sdk[mcp]"
```

New releases are published to Pendo's Python repository on JFrog, not to
PyPI, which keeps only earlier ones. The repository holds this one package,
so it is an extra index beside PyPI, never a replacement for it, and the
entry stays. In the project's dependency file, pin the newest release
(`pendo-server-sdk[mcp]==<version>`; `pip index versions pendo-server-sdk`
with the same `--extra-index-url` shows it) and put the index line with the
pin, so the pin resolves in the project's own builds and not only on this
machine:

```
--extra-index-url https://pendo.jfrog.io/artifactory/api/pypi/pendo-server-sdk/simple
pendo-server-sdk[mcp]==<version>
```

That is `requirements.txt`. A project managed by Poetry, uv or another tool
gets the same repository as an additional package source in that tool's own
form, scoped to this one package where the tool allows.

### Wire it in

```python
from mcp.server.fastmcp import FastMCP  # mcp 1.x
# from mcp.server.mcpserver import MCPServer  # mcp 2.x
from pendo_sdk.mcp import PendoMCPServer

server = FastMCP("my-mcp")  # MCPServer("my-mcp") on mcp 2.x

PendoMCPServer(
    server=server,
    api_key="<app api key>",
    agent_id="<AA agent id>",
    # endpoint="<non-prod base URL>",
    # visitor_id=lambda req: req.headers.get("x-user-id") if req else None,
    # account_id="static-account",
)

@server.tool()
def my_tool(...):
    ...  # register before or after PendoMCPServer(...) — both fine
```

On the low-level API, pass the `Server` instance the same way:
`PendoMCPServer(server=my_lowlevel_server, api_key=..., agent_id=...)`.

Rules that matter:

- **MCP-only is the default.** `PendoMCPServer.__init__` calls
  `pendo_sdk.init(..., auto_patch=False)` for you, so even if the server's
  tools call OpenAI/Anthropic internally, those calls emit nothing. Do NOT
  also call `pendo_sdk.init()` yourself on an MCP-only server: a later
  `init()` is not ignored. It turns on agent tracing on the wrapper's
  pipeline and, with its default `auto_patch=True`, patches the LLM client
  libraries, so those calls start sending events.
- **Coexistence** (the user explicitly wants a regular agent traced in the
  same process): construct `PendoMCPServer(server, agent_id=...)` and call
  `pendo_sdk.init(agent_id=...)` with **different agent ids** — they must
  surface as separate agents in Pendo. Either order works; the pipeline is
  shared, and MCP events keep the wrapper's own agent id. Reusing one agent
  id triggers an SDK warning. One process has one pipeline, so one API key,
  endpoint and set of `redaction_rules` for everything in it, MCP events
  included, fixed by whichever call builds it: a later `init()` cannot
  change the key or endpoint and names the ones it was passed in one
  warning, and its `redaction_rules` apply only when the pipeline has none.
  So when redaction rules or custom batching are wanted, call `init()`
  first; the wrapper then needs only `server` and its own `agent_id`, and
  constructing it logs `pendo_sdk.init() has already been called. Ignoring
  duplicate initialization.` once, which is expected (the wrapper joined
  the pipeline). This skill wires the MCP server only: the regular agent's
  own wiring (identity, turns) is setup-agent-analytics' job.
- **Redaction: local rules, plus the classes enabled in Pendo.** To redact
  the customer's own identifiers, pass
  `redaction_rules=[RedactionRule("account", r"ACCT-[0-9]{6}")]` (`from
  pendo_sdk import RedactionRule`; Python `re` syntax, at most 20 rules, one
  capture group at most) straight to `PendoMCPServer(...)`; it forwards them
  to `init()`. With `tracer_provider=` pass them to `PendoSpanExporter(...)`
  instead. A bad rule raises `RedactionRuleError` at startup. The redaction
  classes (emails, cards, SSNs, IPs, dates, …) come from the agent's settings
  in Pendo and need no code. They arrive with the SDK's first settings fetch,
  so the first calls of a process (a stdio server started per session, a
  serverless invocation) can go out without them: a value that must never
  leave the process needs a local rule. Do **not** add `redact=True`: it is
  deprecated and warns.
- **Advanced: customizing batch_size / flush_interval_ms.**
  `PendoMCPServer` has no parameter for `batch_size` or
  `flush_interval_ms`. To set them on an MCP-only server, call
  `pendo_sdk.init(api_key=..., agent_id=..., batch_size=...,
  auto_patch=False, ...)` yourself **before** constructing `PendoMCPServer`
  with the *same* `agent_id`: the wrapper then joins that pipeline and its
  settings apply. The order matters (an `init()` after the wrapper cannot
  change these settings), and so does `auto_patch=False` (without it you
  break the MCP-only contract). The SDK then logs two warnings: that
  `init()` has already been called (the wrapper's own call, ignored), and
  that the agent id is used by both `init()` and `PendoMCPServer`. On an
  MCP-only server, where `init()` is there only to carry these settings,
  both are expected.
- **Message content: a Pendo setting, plus a local off switch.** Whether
  message text is kept is the agent's "Collect message content" setting in
  Pendo. The SDK fetches it in the background and, when it is off, sends text
  as `""` with `messageContentWithheld: true`. There is nothing to wire by
  default. A user who must guarantee that no text leaves the process (before
  the first fetch, on a failed fetch, or after someone turns the setting back
  on) can turn on the local switch: `withhold_message_content=True` on
  `PendoMCPServer` or `pendo_sdk.init()` (or on `PendoSpanExporter` when the
  host owns the tracer provider), or `PENDO_WITHHOLD_MESSAGE_CONTENT=true` in
  the environment. It withholds from the first event and the SDK then never
  fetches the setting. It can only withhold, never turn collection on, and
  `False` does not override the variable. Add it only when the user asks. If the user wants
  to drop specific events themselves, point them at the `before_send` hook
  (README "Filtering events before send"); don't add it by default. It fails
  closed (a raising or slow hook drops the event), and on stdio
  `Decision.DROP_CONVERSATION` mutes the SDK until restart, because every call
  shares one conversation.
- **The host already owns an OpenTelemetry provider** (exporter-only): don't
  call `init()`. Add `PendoSpanExporter(...)` (reads `PENDO_*`; put
  `before_send` here if wanted) to the host's provider and construct
  `PendoMCPServer(server, tracer_provider=provider)`. The wrapper then builds no
  pipeline and never flushes; the host flushes its provider.
- **stdio transport**: stdout is the JSON-RPC channel. Never `print()` in tool
  handlers or elsewhere in the process — it corrupts the protocol stream. To
  see the SDK's own logs (`pendo_sdk` logger, e.g. the
  `Exported N event(s) to ...` line on successful export), configure logging
  to stderr, which is safe: `logging.basicConfig(level=logging.INFO,
  stream=sys.stderr)`. Without this, Python's logging module stays silent for
  INFO-level SDK logs by default.
- **Streamable HTTP with per-session servers**: construct `PendoMCPServer(...)`
  for each session's server with the same `agent_id` — safe; one pipeline per
  process, sessions become separate conversations.
- **Identity resolvers**: `visitor_id`/`account_id` accept a static string or
  `Callable[[req], Optional[str]]`. `req` is the Starlette `Request` on
  HTTP/SSE transports (`req.headers`, `req.query_params`) and `None` on
  stdio (use static values there, or return `None`).
- **Custom event properties** (only when asked):
  `PendoMCPServer(..., event_properties=fn)`. See
  [Custom event properties on tool calls](#custom-event-properties-on-tool-calls).
- **Shutdown**: `pendo_sdk.flush()` blocks synchronously until buffered spans
  are exported (or the internal timeout elapses) — no extra sleep needed
  before a short-lived process exits, unlike SDKs where flush is
  fire-and-forget. Call `pendo_sdk.flush()` (or `shutdown()`) once the
  server's `run()`/serve loop returns.

### Verify data is flowing

1. **Export log**: with logging configured to stderr (see above),
   `[pendo_sdk] Exported N event(s) to <endpoint>/data/agenticsdk/<redacted> [200, attempt 1]`
   (`<redacted>` is literal: the SDK never logs the key).
   No line → check `api_key`, endpoint region, and that `PendoMCPServer(...)`
   was constructed before traffic (and that logging is actually configured —
   silence can mean "not logged", not "not exported"). A
   `SSL: CERTIFICATE_VERIFY_FAILED` error here is usually a local dev-machine
   issue, not a config one — common on macOS python.org framework installs
   that never ran "Install Certificates.command". Fix by pointing at
   `certifi`'s bundle rather than touching api_key/endpoint:
   `SSL_CERT_FILE=$(python3 -c "import certifi; print(certifi.where())") python my_server.py`.
2. **Drive real traffic — real JSON-RPC traffic, not `FastMCP`'s own Python
   methods.** Calling `await server.list_tools()` / `await server.call_tool()`
   directly looks like a fast sanity check but bypasses the instrumentation
   entirely: `PendoMCPServer` wraps the lowlevel `Server`'s `request_handlers`
   dict, which those convenience methods never go through. You'll see no
   injected `user_intent` and no virtual `get_additional_tools`, and
   (falsely) conclude the wiring is broken. Verify over the real protocol
   instead, with Claude Code as the MCP client:
   `claude -p "<use the tools>" --mcp-config <cfg> --allowedTools "mcp__<name>__*"`
   exercises `tools/list` + `tools/call` including the injected `user_intent`
   parameter, exactly like a customer's AI client. For a stdio server, `<cfg>`
   points at the command that runs it (e.g. `python my_server.py`).
3. **Wire-level assertions**: in a test, swap `PendoSpanExporter._send_jzb`
   for a list-capturing stub via `SimpleSpanProcessor` to inspect exact wire
   events (`agentTraceType`, `prompt`/`agent_response` content) without a
   network call.
4. **Latency expectations**: export-200 ≠ visible in the UI. Raw storage in
   minutes; hourly expansion ~8 min past the hour; AA aggregations after
   that. Budget **about an hour** end to end. Pendo also redacts
   server-side per the AA agent's config, so stored content may show
   `[city_1]`-style tokens. The SDK redacts in-process too: the classes
   enabled for the agent in Pendo, plus any `redaction_rules`. So tool
   arguments, tool output, error messages and `eventProperties` may show
   `[EMAIL_REDACTED]`/`[DATE_REDACTED]`-style tokens. Both are correct
   behavior, not data loss; to keep a value, turn its class off in the agent's
   settings in Pendo.

---

## TypeScript (`pendo-server-sdk`)

### Find the MCP server

Look for `@modelcontextprotocol/sdk` usage: `new McpServer(` (high-level) or
`new Server(` (low-level). Both are accepted — the wrapper unwraps
`McpServer.server` itself.

### Install

`npm install pendo-server-sdk` (tell the user; don't run it yourself unless asked).
When you add it to `package.json` by hand, use the newest release
(`npm view pendo-server-sdk version` shows it).

### Wire it in

```ts
import { initMcp } from "pendo-server-sdk";
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

const server = new McpServer({ name: "my-mcp", version: "1.0.0" });

initMcp({
  server,
  apiKey: "<app api key>",
  agentId: "<AA agent id>",
  // endpoint: "<non-prod base URL>",
  // visitorId: (ctx) => ctx?.requestInfo?.headers?.["x-user-id"] ?? null,
  // accountId: "static-account",
  // redactionRules: [{ label: "account", pattern: "ACCT-[0-9]{6}" }],
  // batchSize: 512, flushIntervalMs: 2000,
});

server.registerTool(/* ... */);   // before or after initMcp — both fine
```

On published SDK versions that predate `initMcp` (≤ 0.9.19), use the class
form with the same options: `new PendoMCPServer({ server, apiKey, agentId, ... })`.
Check with `typeof pendo.initMcp === "function"`.

Rules that matter:

- **MCP-only is the default.** Do NOT also call `pendo.init()` — `initMcp()`
  is the complete setup and never patches LLM client libraries. Even if the
  server's tools call OpenAI/Anthropic internally, those calls emit nothing.
- **Coexistence** (the user explicitly wants a regular agent traced in the
  same process): call both `initMcp()` and `init()` with **different
  agentIds** — they must surface as separate agents in Pendo. Either order
  works; the pipeline is shared. Reusing one agentId triggers an SDK warning.
- **Redaction: local rules, plus the classes enabled in Pendo.** To redact
  the customer's own identifiers, pass
  `redactionRules: [{ label: "account", pattern: "ACCT-[0-9]{6}" }]`
  (JavaScript `RegExp` syntax, at most 20 rules, one capture group at most)
  to `initMcp()`. When the host owns the tracer provider, put them on
  `new PendoSpanExporter({...})` instead: `PendoMCPServer` throws when it is
  given both `tracerProvider` and `redactionRules`. A bad rule throws
  `RedactionRuleError` at startup. The redaction classes (emails, cards, SSNs,
  IPs, dates, …) come from the agent's settings in Pendo and need no code.
  They arrive with the SDK's first settings fetch, so the first calls of a
  process (a stdio server started per session, a serverless invocation) can
  go out without them: a value that must never leave the process needs a
  local rule. Do **not** add `redact: true`: it is deprecated and warns.
- **stdio transport**: stdout is the JSON-RPC channel. The SDK (>= 0.11.0)
  logs only to stderr; the server's own code must use `console.error`, never
  `console.log`. Older SDKs log to stdout: upgrade rather than redirect.
- **Streamable HTTP with per-session servers**: call `initMcp()` for each
  session's server with the same agentId — safe; one pipeline per process,
  sessions become separate conversations.
- **Identity resolvers** receive the tool handler's `extra` on HTTP
  transports (`extra.requestInfo.headers`, `extra.sessionId`) and `null` on
  stdio (use static values there).
- **Custom event properties** (only when asked): `eventProperties` on
  `initMcp()` / `new PendoMCPServer({...})`. See
  [Custom event properties on tool calls](#custom-event-properties-on-tool-calls).
- **ESM apps**: MCP instrumentation is instance-based and ESM-safe. The
  general `init()` auto-patching patches the CJS copy of openai/anthropic,
  which ESM imports bypass; in a coexistence setup that also records an
  Anthropic client, instrument that client where it is built:
  `const client = instrumentAnthropic(new Anthropic());` (needs the newest
  stable `pendo-server-sdk`; covers `messages.create` and Managed Agents
  `beta.sessions`).
- **Message content**: whether message text is collected is a per-agent
  setting in Pendo ("Collect message content"); the SDK fetches it and
  withholds text itself when it is off. A user who must guarantee that no
  text leaves the process can turn on the local off switch:
  `withholdMessageContent: true` on `initMcp()`/`init()` (or on
  `new PendoSpanExporter({...})` when the host owns the provider), or
  `PENDO_WITHHOLD_MESSAGE_CONTENT=true`. It withholds from the first event,
  the SDK then never fetches the setting, and it can never turn collection
  on (`false` does not override the variable). Add it only when asked. A user who wants to drop specific events (a sensitive tool, a
  conversation) can add the `beforeSend` hook (`docs/typescript-sdk-guide.md`,
  "Message content and `beforeSend`"). Don't add a hook to the default wiring.
  It fails closed, and on stdio `"drop_conversation"` mutes the SDK until
  restart, because every call shares one conversation.
- **OpenTelemetry 2.x host with `init()`** (coexistence): with the newest stable
  release, `init()` on a host whose registered provider has no `addSpanProcessor` runs in
  fallback mode instead of recording nothing — Pendo's own spans (MCP, patched
  LLM clients, decorators) go to a private pipeline; the host's spans are not
  sent to Pendo and the host never sees Pendo's.
- **Host owns the tracer provider** (exporter-only, e.g. OpenTelemetry 2.x, no
  `init()`): put `new PendoSpanExporter({...})` (put `beforeSend` here if
  wanted) on the host's provider and use
  `new PendoMCPServer({ server, tracerProvider })` instead of `initMcp()`. The
  wrapper then builds no pipeline and never flushes; the host flushes its
  provider.
- **Shutdown**: `flush()`/`shutdown()` cover the MCP pipeline and return a
  promise that resolves once the export has settled — for short-lived
  processes `await flush()` (or `await shutdown()`) before exit.

### Verify data is flowing

1. **Export log** (stderr):
   `[pendo_sdk] Exported N event(s) to <endpoint>/data/agenticsdk/<redacted> [200, attempt 1]`
   (`<redacted>` is literal: the SDK never logs the key).
   No line → check apiKey, endpoint region, and that the wrapper was
   constructed before traffic.
2. **Drive real traffic** with Claude Code as the MCP client:
   `claude -p "<use the tools>" --mcp-config <cfg> --allowedTools "mcp__<name>__*"`
   — exercises tools/list + tools/call including the injected `user_intent`
   parameter, exactly like a customer's AI client.
3. **Wire-level assertions**: the SDK's `e2e/` directory (`sdks/typescript/e2e`
   in `pendo-io/pendo-sdk`) has the full harness — a local capture sink
   (`sink.cjs`), a dogfood server, and `check.mjs` (agentId purity,
   zero-LLM-leakage). Point the endpoint at the sink to inspect exact wire
   events. See its `README.md`.
4. **Latency expectations**: export-200 ≠ visible in the UI. Raw storage in
   minutes; hourly expansion ~8 min past the hour; AA aggregations after
   that. Budget **about an hour** end to end. Pendo also redacts
   server-side per the AA agent's config, so stored content may show
   `[city_1]`-style tokens. The SDK redacts in-process too: the classes
   enabled for the agent in Pendo, plus any `redactionRules`. So tool
   arguments, tool output, error messages and `eventProperties` may show
   `[EMAIL_REDACTED]`/`[DATE_REDACTED]`-style tokens. Both are correct
   behavior, not data loss; to keep a value, turn its class off in the agent's
   settings in Pendo.

---

## Go (`github.com/pendo-io/go-sdk`)

### Prerequisites

- Go 1.25 or later for a server on the official MCP Go SDK (the adapter
  module's floor); the core module on its own needs Go 1.23.
- Full conversations activated for the agent in Pendo (Product → Agent
  Analytics → Add and configure AI agents).
- The app's **Public App ID** (Settings → Subscription settings →
  Applications, subscription admin).
- The **Agent ID** (Product → Agent Analytics → settings icon next to the
  agent name).

### Find the MCP server

Look for `github.com/modelcontextprotocol/go-sdk` (`mcp.NewServer(`) — the
official Go MCP SDK. Other frameworks (e.g. `mark3labs/mcp-go`) are also
supported, but through the core client rather than the adapter — see Custom
integrations below.

### Install

The core SDK has no third-party dependencies. The MCP-framework adapter is a
separate module, so the framework dependency only enters the tree if it's used:

```bash
# Servers built on the official MCP Go SDK (github.com/modelcontextprotocol/go-sdk)
go get github.com/pendo-io/go-sdk/adapters/gosdk

# Core only (custom integrations and other MCP frameworks)
go get github.com/pendo-io/go-sdk
```

### Wire it in

Add one line after constructing the server. Every tool call is then captured
and sent to Pendo automatically — prompts, tool requests, tool responses,
and agent responses.

```go
import (
    "github.com/modelcontextprotocol/go-sdk/mcp"
    "github.com/pendo-io/go-sdk/adapters/gosdk"
)

s := mcp.NewServer(&mcp.Implementation{Name: "my-server", Version: "1.0.0"}, nil)
client := gosdk.Instrument(s, "your-pendo-app-id", "your-agent-id")
defer client.Flush(context.Background())
```

Events are sent asynchronously so a slow send never delays a tool response.
`Flush` waits for in-flight events at shutdown — important for short-lived
servers (stdio transports especially), which can otherwise exit before the
last events send. Long-running HTTP/SSE servers don't need it.

**Set visitor and account identity.** For a server that always acts for one user:

```go
gosdk.Instrument(s, appID, agentID,
    gosdk.WithVisitor("user@example.com"),
    gosdk.WithAccount("acme-corp"),
)
```

For a server that handles many users, resolve identity per request:

```go
gosdk.Instrument(s, appID, agentID,
    gosdk.WithIdentityFunc(func(ctx context.Context, req *mcp.CallToolRequest) (visitorID, accountID string) {
        user := auth.UserFromContext(ctx)
        return user.Email, user.AccountID
    }),
)
```

**User intent is captured for you.** The adapter adds a required
`user_intent` string property to every tool's advertised input schema and
strips it from the arguments before the tool's own handler runs, so the
calling model supplies the end user's question on every call and the SDK
reports it as the conversation prompt. Don't add an intent parameter to the
tool schemas yourself. A server instrumented with an older SDK may still have
callers sending a `userQuery` argument: it is accepted as a deprecated alias,
with a one-time warning.

**Conversation grouping.** Tool calls group into conversations by the MCP
session ID (Streamable HTTP/SSE). For stdio or in-process transports, which
have no session ID, the SDK falls back to one conversation per server run
and logs one warning (`falling back to a fixed per-process
conversation id`). `gosdk.WithRequireConversationID()` turns the fallback
off: a call with no session ID is then not recorded, and `WithOnEmit`
receives a `pendo.MissingConversationIDError`.

**Message content.** Whether message text is collected is the agent's
"Collect message content" setting in Pendo. The client fetches it in the
background and, when it is off, blanks the text itself. There is nothing to
wire by default. A user who must guarantee that no text leaves the process
can turn on the local off switch: `gosdk.WithWithholdMessageContent()` (core:
`Config.WithholdMessageContent = true`) or `PENDO_WITHHOLD_MESSAGE_CONTENT=true`.
It withholds from the first event, the client then never fetches the setting,
and it can never turn collection on. Add it only when asked. A user who wants to drop
specific events can add the pre-send hook, `gosdk.WithBeforeSend` (core:
`Config.BeforeSend`; README "beforeSend hook"); don't add it by default. It
fails closed (a panic, a timeout or an invalid decision drops the event), and
on stdio `pendo.DropConversation` mutes the SDK until restart, because every
call shares one conversation. With `EmitToolCall` (core, synchronous) the
hook's latency lands on the tool call.

**Custom event properties** (only when asked):
`gosdk.WithEventPropertiesFunc(fn)` on `gosdk.Instrument`. See
[Custom event properties on tool calls](#custom-event-properties-on-tool-calls).

**Redaction: local rules, plus the classes enabled in Pendo.** To redact the
customer's own identifiers, compile rules once and pass them to the adapter
(core: `Config.Redaction`; RE2 syntax, at most 20 rules):

```go
redaction := pendo.MustCompileRedaction(
	pendo.RedactionRule{Label: "account", Pattern: `ACCT-[0-9]{6}`}, // → [ACCOUNT_REDACTED]
)
gosdk.Instrument(s, appID, agentID, gosdk.WithRedaction(redaction))
```

`pendo.CompileRedaction` returns a `*pendo.RedactionRuleError` instead of
panicking. The redaction classes (emails, cards,
SSNs, IPs, dates, …) come from the agent's settings in Pendo and need no code.
They arrive with the client's first settings fetch, so the first calls of a
process (a stdio server started per session, a serverless invocation) can go
out without them: a value that must never leave the process needs a local
rule.

### Custom integrations (no MCP framework)

The core client works with any Go service — build the tool call and emit it:

```go
import pendo "github.com/pendo-io/go-sdk"

client := pendo.New(pendo.Config{
    APIKey:  "your-pendo-app-id",
    AgentID: "your-agent-id",
})

err := client.EmitToolCall(ctx, pendo.ToolCall{
    ConversationID: threadID, // same id for every turn — groups the conversation
    ToolName:       "get_weather",
    UserIntent:     userMessage,
    Arguments:      map[string]any{"location": "Denver"},
    Output:         toolOutput,
    VisitorID:      currentUser.Email,
    AccountID:      currentUser.PendoAccountID,
    StartedAt:      start,
    EndedAt:        time.Now(),
})
```

`EmitToolCall` sends synchronously and returns the delivery error. The async
variants (`EmitToolCallAsync`, `EmitFinalResponseAsync`) send off the request
path; call `client.Flush(ctx)` before the process exits to wait for them.

### Verify data is flowing

1. **Watch the emit outcome.** Register a callback to log delivery results
   during rollout:

   ```go
   gosdk.WithOnEmit(func(conversationID string, eventCount int, err error) {
       if err != nil {
           log.Printf("pendo emit failed: %v", err)
       }
   })
   ```

   Delivery failures are otherwise silent by default.
2. **Drive a real conversation** in dev/staging with a test prompt.
3. **Check Agent Analytics.** Conversation data is processed in hourly
   batches — after the code is live, new messages typically appear within
   15 minutes after the start of the next batch. Go to Product → Agent
   Analytics, select the agent, and open the Conversations tab.
4. **Check for trace data.** Conversations with trace data show an activity
   icon next to the relevant prompt/response; select it to open the
   Conversation trace view.

### Troubleshooting

| Check | What to look for |
|-------|-------------------|
| Missing or incorrect `agentId` | Required, and must match an Agent ID configured in Pendo for an agent belonging to the app the API key resolves to. |
| Wrong App ID or endpoint | The SDK sends to `https://app.pendo.io/data/agenticsdk/<apiKey>`. Verify `apiKey` is the Pendo Public App ID (an application key, not a subscription/integration key) and that outbound traffic to this endpoint is allowed. |
| Emit errors are invisible | Delivery failures are silent by default — add `WithOnEmit` (or check the error from `EmitToolCall`) to surface HTTP errors during setup. |
| No prompt events | Prompts come from the `user_intent` argument, which the adapter adds to every tool schema — confirm `tools/list` shows it and the calling model populates it. |
| Everything in one conversation (stdio), or a one-time warning about a fallback conversation id | stdio/in-process transports have no MCP session ID; the SDK groups by one fallback conversation per server run and warns once. Use Streamable HTTP for real per-session grouping, or `gosdk.WithRequireConversationID()` to record no call that lacks a session ID. |
| Last events of a run missing | Emission is asynchronous; a process that exits right after a tool call can drop the in-flight send. Call `client.Flush(ctx)` (on the client returned by `Instrument`) before exit. |

**Note:** the adapter records tool calls only. A `user_reaction` event
(thumbs up/down) is sent explicitly, with `client.EmitReaction(ctx,
pendo.Reaction{...})` on the client `Instrument` returns.

---

## Java (`io.pendo`)

### Prerequisites

- JDK 17 or later.
- The **Application API Key** and the **Agent ID** (Phase 1).

### Pick the artifact

Java has four artifacts and a server takes exactly one. Two facts choose it:
whether Spring AI builds the MCP server, and which MCP Java SDK generation
the build resolves.

```bash
mvn -q dependency:tree -Dincludes=io.modelcontextprotocol.sdk,org.springframework.ai   # or: gradle dependencies | grep -E 'modelcontextprotocol|springframework.ai'
```

| Who builds the server | Resolved `io.modelcontextprotocol.sdk:mcp*` | Add | Wiring |
|---|---|---|---|
| Spring AI 2.x (Spring Boot 4): a `spring-ai-starter-mcp-server*` dependency; `@McpTool` methods, `ToolCallback` beans or tool specification beans; no explicit builder | 1.0 or later (2.x today) | `io.pendo:pendo-sdk-spring-ai` | none: [the starter](#spring-ai-the-starter) |
| Spring AI 1.1+ (Spring Boot 3.5), same shape | 0.x (0.18.x) | `io.pendo:pendo-sdk-spring-ai-0x` | none: [the starter](#spring-ai-the-starter) |
| The application: `McpServer.sync(` / `McpServer.async(` with `.tools(...)` | 1.0 or later (2.x today) | `io.pendo:pendo-sdk-mcp` | [the adapter](#any-other-server-the-adapter) |
| The application, same shape | 0.x (0.18.x) | `io.pendo:pendo-sdk-mcp-0x` | [the adapter](#any-other-server-the-adapter) |

Spring AI 1.0.x is not supported (its MCP Java SDK is older than the 0.18.3
the SDK needs): upgrade to Spring AI 1.1 or later first. Name the artifact in
the one-line confirmation (Phase 0).

### Install

Add the one artifact picked above (tell the user; don't run the build
yourself unless asked). The SDK is published to Pendo's Maven repository on
JFrog, `https://pendo.jfrog.io/artifactory/pendo-sdk-release`, not to Maven
Central, so the build needs the repository entry as well as the dependency,
and the entry stays. Put it in the build that resolves the dependency (with
Gradle that may be `settings.gradle(.kts)` when `dependencyResolutionManagement`
is in use) and, where the build tool allows, scope it to the `io.pendo` group
so nothing else is looked up there. Pin the exact release: the newest stable
version listed in
`https://pendo.jfrog.io/artifactory/pendo-sdk-release/io/pendo/pendo-sdk-mcp/maven-metadata.xml`
(the highest one with no suffix; every `io.pendo` artifact carries the same
number). `pendo-sdk-core` arrives transitively; the MCP SDK is `provided`, so
the customer's own version is the one used. A version with a suffix is a
pre-release build, offered for trying a fix; never pin a customer build to
one.

```xml
<repositories>
  <repository>
    <id>pendo-sdk-release</id>
    <url>https://pendo.jfrog.io/artifactory/pendo-sdk-release</url>
    <snapshots><enabled>false</enabled></snapshots>
  </repository>
</repositories>

<dependency>
  <groupId>io.pendo</groupId>
  <artifactId>pendo-sdk-mcp</artifactId>   <!-- the artifact picked above -->
  <version>X.Y.Z</version>   <!-- the newest stable release, see above -->
</dependency>
```

```kotlin
repositories {
    mavenCentral()
    exclusiveContent {
        forRepository { maven { url = uri("https://pendo.jfrog.io/artifactory/pendo-sdk-release") } }
        filter { includeGroup("io.pendo") }
    }
}

dependencies {
    implementation("io.pendo:pendo-sdk-mcp:X.Y.Z")   // the artifact picked above, at the newest stable release
}
```

### Spring AI: the starter

The dependency is the whole integration: write no code. At startup the
starter creates one `PendoMcpServer` bean, wraps every tool specification
list Spring AI collects (sync, async and stateless) and adds
`get_additional_tools` once.

Configure it with properties:

```properties
pendo.api-key=<app api key>
pendo.agent-id=<AA agent id>
# pendo.endpoint=<non-prod base URL>
# pendo.visitor-id=static-visitor
# pendo.account-id=static-account
# pendo.redaction.rules[0].label=account
# pendo.redaction.rules[0].pattern=ACCT-[0-9]{6}
```

or with the environment variables Spring binds to the same properties:
`PENDO_API_KEY`, `PENDO_AGENT_ID`, `PENDO_ENDPOINT`, `PENDO_VISITOR_ID`,
`PENDO_ACCOUNT_ID`. With no key or no agent id from either source the
application still starts: the SDK is disabled and logs one warning naming
what is missing.

- **Two off switches.** `pendo.spring-ai.enabled=false` turns the starter
  off, so nothing is wrapped. `pendo.disabled=true` (or `PENDO_DISABLED`)
  keeps the tools wrapped and sends nothing.
- **Per-request identity, redaction and every other builder option** go
  through a `PendoConfigCustomizer` bean, applied after the properties:

  ```java
  @Bean
  PendoConfigCustomizer pendoIdentity() {
      return builder -> builder
              .visitorIdResolver(context -> (String) context.transportAttribute("x-user-id"));
  }
  ```

  Keep it free of dependencies such as repositories: it is created while
  Spring is still post-processing beans. Spring AI's HTTP transports set no
  context extractor, so `transportAttribute(...)` holds a header only when the
  application replaces the transport bean with one that sets a
  `contextExtractor`; without that, HTTP callers are recorded as `anonymous`.
- **An application-declared `PendoMcpServer` bean wins:** the starter creates
  none and wraps with that one. A tool the application already wrapped is not
  wrapped twice.
- **Tools added after startup** with `server.addTool(...)` bypass the starter:
  inject the `PendoMcpServer` bean and call `server.addTool(pendo.wrap(spec))`.

### Any other server: the adapter

Create one `PendoMcpServer` per process and pass the tool specifications
through it on the way into the server builder. Wrapping the tools is the
whole integration.

```java
import io.pendo.sdk.PendoConfig;
import io.pendo.sdk.mcp.PendoMcpServer;

// The key and agent id come from PENDO_API_KEY and PENDO_AGENT_ID (PENDO_ENDPOINT for a non-prod stack).
PendoMcpServer pendo = PendoMcpServer.create(PendoConfig.builder()
        // .apiKey("<app api key>").agentId("<AA agent id>")   // or set them here; a value set in code wins
        // .endpoint("<non-prod base URL>")
        // .visitorId("static-visitor").accountId("static-account")
        // .visitorIdResolver(ctx -> (String) ctx.transportAttribute("user-id"))
        // .addRedactionRule(RedactionRule.of("account", "ACCT-[0-9]{6}"))   // io.pendo.sdk.RedactionRule
        // .requireConversationId(true).onDeliveryFailure(f -> ...)
        .build());

McpSyncServer server = McpServer.sync(transportProvider)
        .serverInfo("my-mcp", "1.0.0")
        .capabilities(ServerCapabilities.builder().tools(true).build())
        .tools(pendo.wrapAll(echoTool(), addTool()))   // was: .tools(echoTool(), addTool())
        .build();
```

With no key or no agent id from either source, `build()` still succeeds: the
SDK is disabled, logs one warning naming what is missing, and the server runs
as before. So write no environment lookup and no "skip when unset" branch of
your own.

- **Specs are wrapped, not the handler layer.** Unlike the other four SDKs,
  a tool that reaches the server without going through `wrap` / `wrapAll` is
  invisible to Pendo. Tools added at runtime: `server.addTool(pendo.wrap(spec))`;
  removed: `server.removeTool(name)` then `pendo.forgetTool(name)`. `wrap` and
  `wrapAll` take sync, async and stateless specifications; the list forms are
  `wrapSync`, `wrapAsync`, `wrapStatelessSync` and `wrapStatelessAsync`.
- **`get_additional_tools` exactly once.** `wrapAll` and the list forms
  append the SDK's virtual tool to every batch they wrap, and the MCP server
  rejects a duplicate tool name at build time. Wrap in one batch, or `wrap`
  each spec and register `pendo.virtualTool()` (stateless:
  `pendo.statelessVirtualTool()`) once.
- **One `PendoMcpServer` per process.** Each `create` starts its own delivery
  thread and shutdown hook. Streamable HTTP with per-session servers: wrap
  every session's tools with the same instance, same agentId.

### Rules for both

- **`user_intent` is required, and the 2.x server validates by default.** A
  host that omits it is refused before the handler runs. That is the intended
  behavior; `.validateToolInputs(false)` on the server builder is the escape
  hatch. The 0.x generation never validates arguments.
- **Tests that pin the tool list.** Instrumentation changes what the server
  advertises: every tool gains a required `user_intent` property, and one
  tool, `get_additional_tools`, is added. Keep a test that asserts the exact
  catalogue on the uninstrumented server: with the starter,
  `@SpringBootTest(properties = "pendo.spring-ai.enabled=false")` on that test
  (`pendo.disabled=true` does not restore the catalogue); with the adapter,
  build the test's server from the unwrapped specifications.
- **MCP-only.** Only wrapped tools are instrumented; nothing patches LLM
  client libraries.
- **Redaction: local rules, plus the classes enabled in Pendo.** To redact
  the customer's own identifiers, add rules to the builder:
  `.addRedactionRule(RedactionRule.of("account", "ACCT-[0-9]{6}"))`
  (`io.pendo.sdk.RedactionRule`; `java.util.regex` syntax, at most 20 rules,
  one capture group at most), or with the starter the properties
  `pendo.redaction.rules[0].label` / `pendo.redaction.rules[0].pattern`. A bad
  rule fails startup with `RedactionRuleException`. The redaction classes
  (emails, cards, SSNs, IPs, dates, …) come from the agent's settings in Pendo
  and need no code. They arrive with the SDK's first settings fetch, so the
  first calls of a process (a stdio server started per session, a serverless
  invocation) can go out without them: a value that must never leave the
  process needs a local rule. Do **not** add `.redact(true)`: it is deprecated
  (and fails a `-Werror` build that has deprecation lint on).
- **Message content is a Pendo setting, plus a local off switch.** Whether
  message text is collected is the agent's "Collect message content" setting
  in Pendo. The SDK fetches it in the background and withholds text itself
  when it is off. There is nothing to wire by default. A user who must
  guarantee that no text leaves the process can turn on
  `PendoConfig.Builder.withholdMessageContent(true)` or
  `PENDO_WITHHOLD_MESSAGE_CONTENT=true`: it withholds from the first event,
  the SDK then never fetches the setting, and it can never turn collection on.
  Add it only when asked. A user who wants to drop specific events can add
  `PendoConfig.Builder.beforeSend(...)` (README "Message content and
  `beforeSend`"); don't add it by default. The hook runs on the tool-call path,
  so its latency (up to its timeout, 500 ms by default) lands on each event of
  the call; it fails closed, and on stdio `DROP_CONVERSATION` mutes the SDK
  until restart.
- **stdio transport:** stdout is the JSON-RPC channel. Route all logging to
  stderr or a file (SLF4J Simple: `org.slf4j.simpleLogger.logFile=System.err`;
  Spring Boot: `logging.pattern.console=` plus `logging.file.name=...`).
- **Identity resolvers** run once per `tools/call`, before the handler, on the
  request thread. `RequestContext.transportAttribute(key)` reads what the
  transport's `contextExtractor` stored. Null/blank → the static value; a
  throw is logged and never affects the call. stdio has no request context:
  use static values or env vars. A blank visitor goes on the wire as
  `anonymous`, with a one-time WARN (`pendo: tool call "…" has no visitor
  configured or resolved; recording visitorId as "anonymous"`).
- **Custom event properties** (only when asked):
  `PendoConfig.Builder.eventPropertiesResolver(fn)`; with the starter, set
  it in the `PendoConfigCustomizer` bean. See
  [Custom event properties on tool calls](#custom-event-properties-on-tool-calls).
- **Conversation id = MCP session id.** No session id (stdio, or a client
  that sends none) → the call is recorded with an empty conversation id plus
  a one-time warning (`recorded without a conversationId`);
  `.requireConversationId(true)` skips such calls instead. No fallback id is
  generated.
- **Shutdown:** nothing to register. A JVM hook drains for up to 10 s (SIGTERM
  fine, SIGKILL not). Call `pendo.close()` when the server is disposed without
  exiting the JVM. Knobs: `batchSize` 512, `flushInterval` 2 s,
  `maxQueueSize` 2048, `shutdownTimeout` 10 s.

### Verify data is flowing

1. **Quiet on success, loud on failure.** The Java SDK logs no success line.
   Failures go to `System.Logger` `io.pendo.sdk` at WARNING (the JDK default
   prints them to stderr; with SLF4J add `org.slf4j:slf4j-jdk-platform-logging`).
   After a few tool calls, the only `pendo:` lines should be the one-time
   advisories (no visitor configured; no session id); any line mentioning
   `ingestion`, `delivery` or `discarded` is a failed batch. A rejected key:
   `pendo: ingestion at <endpoint> rejected the API key (HTTP 401 Unauthorized); check PendoConfig.Builder.apiKey; N event(s) discarded`.
   Don't trust silence alone — confirm the logger is actually routed.
2. **Drive real traffic** over the protocol (MCP Inspector, or Claude Code
   with `--mcp-config`), so `tools/list` shows `user_intent` and
   `get_additional_tools` and `tools/call` carries the intent.
3. **Wire-level assertions:** point the endpoint at a local sink and read
   the `/data/agenticsdk/<key>` requests (`contract/harness/sink.mjs` in
   `pendo-io/pendo-sdk`, or any HTTP server). Expect `tool_request` /
   `tool_response` pairs with `user_intent` stripped from the recorded
   arguments and the catalog attached once per conversation.
4. **`onDeliveryFailure`** for code-level visibility: the callback receives
   `DeliveryFailure(endpoint, eventCount, attempts, statusCode, responseDetail, cause, conversationIds)`.
5. **Latency expectations:** as for the other SDKs — a 2xx is acceptance, not
   persistence (a wrong `agentId` is dropped server-side silently); budget
   about an hour before the UI reflects new data.

### Troubleshooting

| Check | What to look for |
|-------|-------------------|
| `Could not find artifact io.pendo:…` at build time | The `pendo-sdk-release` repository entry is missing from the build that resolves the dependency (Gradle: the module's `repositories {}`, or `settings.gradle(.kts)` when `dependencyResolutionManagement` owns them), a Gradle content filter excludes `io.pendo`, or a proxy blocks `pendo.jfrog.io`. |
| `pendo: no API key … the SDK is disabled and will send nothing` at startup | The key or the agent id is unset: `PENDO_API_KEY` / `PENDO_AGENT_ID`, the `pendo.api-key` / `pendo.agent-id` properties, or the builder. |
| `IllegalArgumentException` from `PendoConfig.build()` | A value is present but invalid: whitespace inside the API key, or an endpoint that is not an http(s) URL. |
| Spring AI application, and `tools/list` shows no `user_intent` | The starter is off: `pendo.spring-ai.enabled=false`, the other generation's starter, Spring AI 1.0.x, or no Spring AI MCP server starter on the classpath. |
| `pendo: … rejected the API key (HTTP 401 …)` | Wrong Application API key, or the endpoint doesn't match the region. |
| No delivery warnings and nothing in Pendo | Aggregation lag (about an hour), or `agentId` matches no agent in the app (accepted, then dropped silently). Prove events leave the process with a local sink. |
| `pendo: tool call "…" has no visitor configured or resolved; recording visitorId as "anonymous"` | Advisory, once per process: events are attributed to visitor `anonymous`. Set a visitor id or a `visitorIdResolver` to attribute them to real users. |
| `NoSuchMethodError` / `ClassNotFoundException` in `io.modelcontextprotocol` at startup | Wrong generation: re-check `dependency:tree` and swap to the artifact with or without `-0x`. |
| Server build fails on a duplicate tool `get_additional_tools` | Tools were wrapped in two batches; see the "exactly once" rule. |
| The host's tool calls are rejected as invalid arguments | 2.x validation plus required `user_intent`: fix the host, or `validateToolInputs(false)`. |
| Empty conversation ids / a one-time warning `recorded without a conversationId` | No session id (stdio, or the client sends none); use Streamable HTTP with session ids. |
| Last events of a run missing | The process exited before the hook drained; `pendo.close()` before exit, or a larger `shutdownTimeout`. |

---

## .NET (`Pendo.AgentAnalytics.Mcp`)

### Prerequisites

- .NET 8 or .NET 10.
- The official `ModelContextProtocol` NuGet package, 2.3.0 or later.
- The **Application API Key** and the **Agent ID** (Phase 1).

### Find the MCP server

Look for a `.csproj` with `PackageReference Include="ModelContextProtocol"`
(or `ModelContextProtocol.AspNetCore`). Hosted servers register with
`services.AddMcpServer()` and chain `.WithStdioServerTransport()` /
`.WithHttpTransport()`, `.WithTools<T>()` or `.WithToolsFromAssembly()`; tools
are `[McpServerToolType]` classes with `[McpServerTool]` methods. Servers built
by hand call `McpServer.Create(transport, options)` with an `McpServerOptions`.
Check the resolved version (`dotnet list package | grep ModelContextProtocol`);
the SDK needs 2.3.0 or later.

### Install

Add the one package (tell the user; don't run the build yourself unless
asked). It is published to Pendo's JFrog NuGet repository, which allows
anonymous reads, so the install names that source. Without `--version`,
`dotnet add package` takes the newest stable release from that source and
writes the exact version into the project file; leave it pinned there.
`Pendo.AgentAnalytics` arrives transitively, and the customer's own
`ModelContextProtocol` package is the one used. A
pre-release build, when one is offered for trying a fix, needs `--prerelease`
and its exact version; never pin a customer build to one.

```bash
dotnet add package Pendo.AgentAnalytics.Mcp --source https://pendo.jfrog.io/artifactory/api/nuget/v3/pendo-sdk-nuget-release/index.json
```

### Wire it in

**Hosted servers** (`AddMcpServer()`): add one line to the builder chain. It
covers every tool registered on the builder, before or after the call, and
flushes queued events when the host stops.

```csharp
builder.Logging.AddConsole(o => o.LogToStandardErrorThreshold = LogLevel.Trace);

builder.Services
    .AddMcpServer()
    .WithStdioServerTransport()
    .WithToolsFromAssembly()
    .WithPendoAgentAnalytics();   // reads PENDO_API_KEY / PENDO_AGENT_ID from the environment
```

Settings come from the environment (`PENDO_API_KEY`, `PENDO_AGENT_ID`, and
optionally `PENDO_ENDPOINT`, `PENDO_VISITOR_ID`, `PENDO_ACCOUNT_ID`,
`PENDO_DISABLED`); anything set in code wins:

```csharp
.WithPendoAgentAnalytics(options =>
{
    options.ApiKey = "<app api key>";
    options.AgentId = "<AA agent id>";
    // options.Endpoint = "<non-prod base URL>";
    // options.VisitorId = "static-visitor"; options.AccountId = "static-account";
    // options.VisitorIdResolver = context => context.Services?.GetService<IHttpContextAccessor>()?.HttpContext?.User.Identity?.Name;
    // options.CallerAgentResolver = context => context.Services?.GetService<IHttpContextAccessor>()?.HttpContext?.Request.Headers.UserAgent.ToString();
    // options.RedactionRules = [new RedactionRule("account", @"ACCT-[0-9]{6}")];
    // options.RequireConversationId = true;
})
```

**Servers built with `McpServer.Create(...)`**: create one `PendoMcpServer` and
apply it to the options before the server is created.

```csharp
using ModelContextProtocol.Server;
using Pendo.AgentAnalytics;
using Pendo.AgentAnalytics.Mcp;

using var pendo = PendoMcpServer.Create(PendoConfig.From(new PendoOptions
{
    ApiKey = "<app api key>",
    AgentId = "<AA agent id>",
}));

var options = new McpServerOptions { /* server info, tools */ };
pendo.Apply(options);
await using var server = McpServer.Create(transport, options);
```

Rules that matter:

- **Filters, not wrapped tools.** `WithPendoAgentAnalytics()` and `Apply` add
  request filters, so tools registered on the options or builder are
  instrumented without wrapping. `Apply` must run before the server is created.
- **`get_additional_tools` is added for you.** A host tool registered under
  that name is replaced, with a warning.
- **`user_intent` is required.** The SDK adds it to every tool's input schema
  and removes it before the handler runs.
- **Identity.** `PENDO_VISITOR_ID` / `PENDO_ACCOUNT_ID` are defaults for the
  hosted one-liner only; `PendoMcpServer.Create` takes the options it is given.
  `VisitorIdResolver` / `AccountIdResolver` / `CallerAgentResolver` receive a
  `RequestContext` (`Services`, `Meta`, `CallerAgent`, `ConversationId`,
  `ToolName`, `Arguments`) once per `tools/call`, before the handler. Null/blank
  → the static value (the handshake client info for `CallerAgentResolver`); a
  throw is logged and never affects the call. A blank visitor goes on the wire
  as `anonymous`, with a one-time warning. Over HTTP, record the request's
  `User-Agent` as the caller agent: call `services.AddHttpContextAccessor()` in
  the host, then set `CallerAgentResolver = context => context.Services?.GetService<IHttpContextAccessor>()?.HttpContext?.Request.Headers.UserAgent.ToString()`.
- **Conversation id = MCP session id.** stdio has none, so one conversation is
  used for the life of the process. An HTTP transport without a session id gets
  a fresh conversation for every call; enable sessions to group calls.
- **Caller agent** is the client name and version from the `initialize`
  handshake unless `CallerAgentResolver` returns a value; over HTTP, set it to
  the `User-Agent` as in the Identity rule above.
- **Custom event properties** (only when asked):
  `options.EventPropertiesResolver`. See
  [Custom event properties on tool calls](#custom-event-properties-on-tool-calls).
- **MCP-only.** Nothing patches LLM client libraries.
- **Redaction: local rules, plus the classes enabled in Pendo.** To redact
  the customer's own identifiers, set
  `options.RedactionRules = [new RedactionRule("account", @"ACCT-[0-9]{6}")]`
  (.NET regex syntax, at most 20 rules, one capture group at most). A bad rule
  fails construction with `RedactionRuleException`. The redaction classes
  (emails, cards, SSNs, IPs, dates, …) come from the agent's settings in Pendo
  and need no code. They arrive with the SDK's first settings fetch, so the
  first calls of a process (a stdio server started per session, a serverless
  invocation) can go out without them: a value that must never leave the
  process needs a local rule. Do **not** set `options.Redact = true`: it is
  deprecated (`[Obsolete]`, `PENDO001`).
- **Message content is a Pendo setting, plus a local off switch.** Whether
  message text is collected is the agent's "Collect message content" setting
  in Pendo. The SDK fetches it in the background and withholds text itself
  when it is off. There is nothing to wire by default. A user who must
  guarantee that no text leaves the process can set
  `options.WithholdMessageContent = true` or
  `PENDO_WITHHOLD_MESSAGE_CONTENT=true`: it withholds from the first event,
  the SDK then never fetches the setting, and it can never turn collection on.
  Add it only when asked. A user who wants to drop specific events can set
  `options.BeforeSend` (`docs/install.md`, "Filtering Events Before They Are
  Sent"); don't add it by default. The hook runs on the tool-call path, so its
  latency (up to `BeforeSendTimeout`, 500 ms by default) lands on each event of
  the call; it fails closed, and on stdio `DropConversation` mutes the SDK
  until restart.
- **stdio transport:** stdout is the JSON-RPC channel. The default console
  logger writes to stdout, so anything it logs, including the SDK's own startup
  warning, would corrupt the protocol: keep the `AddConsole(o =>
  o.LogToStandardErrorThreshold = LogLevel.Trace)` line from the hosted snippet.
- **Shutdown:** hosted servers flush when the host stops. With
  `McpServer.Create`, dispose the `PendoMcpServer` (or call `Flush()`) before
  exit. Knobs on `PendoOptions`: `BatchSize` 512, `FlushInterval` 2 s,
  `MaxQueueSize` 2048, `ShutdownTimeout` 10 s.

### Verify data is flowing

1. **Quiet on success, loud on failure.** The .NET SDK logs no success line.
   Warnings go to the host's `ILoggerFactory` (standard error when none is
   supplied). A missing key or agent id logs one warning at startup
   (`disabled: no API key … no events will be sent`) and the SDK stays
   disabled; a failed batch logs a warning naming the endpoint and the number
   of events discarded.
2. **Drive real traffic** over the protocol (MCP Inspector, or Claude Code with
   `--mcp-config`), so `tools/list` shows `user_intent` and
   `get_additional_tools` and `tools/call` carries the intent.
3. **Wire-level assertions:** set `PENDO_ENDPOINT` to a local sink
   (`contract/harness/sink.mjs` in `pendo-io/pendo-sdk`, then
   `curl <base url>/events`). Expect
   the prompt, a `tool_request` / `tool_response` pair and the agent response
   per call, one `conversationId` per session, `callerAgent` set to the
   client's name and version, and `user_intent` absent from the recorded
   arguments.
4. **`OnDeliveryFailure`** on `PendoOptions` for code-level visibility: it
   receives a `DeliveryFailure` when a batch is dropped.
5. **Latency expectations:** as for the other SDKs — a 2xx is acceptance, not
   persistence; budget about an hour before Agent Analytics reflects new data.

### Troubleshooting

| Check | What to look for |
|-------|-------------------|
| Restore can't find `Pendo.AgentAnalytics.Mcp` | the JFrog NuGet source was not passed (`--source` on the install, or add it with `dotnet nuget add source`; check `dotnet nuget list source`), or the pinned version is a pre-release and `--prerelease` was not passed. |
| Restore fails with `NU1605` (package downgrade) naming `System.Text.Json` | A `net8.0` project references `System.Text.Json` itself, below the version the package requires for a security fix: raise that reference to the version the error names (10.0.16 or later). |
| `disabled: no API key …` warning at startup | `PENDO_API_KEY` / `PENDO_AGENT_ID` unset (or `ApiKey` / `AgentId` in code); the SDK stays disabled. |
| `ArgumentException` at startup | A present value is invalid: whitespace in the key or agent id, or `PENDO_ENDPOINT` not an `http(s)` URL. |
| Nothing recorded and no warning | `PENDO_DISABLED` is `true` or `1`, or `Disabled = true` in code. |
| Delivery warnings naming the endpoint | Wrong key, wrong region endpoint, or no network access from the server. Prove events leave the process with a local sink. |
| Every event is visitor `anonymous` | Set `PENDO_VISITOR_ID`, `VisitorId`, or a `VisitorIdResolver`. |
| A new conversation for every call over HTTP | The transport issues no session id; enable sessions. |
| Last events of a run missing | The process exited before the queue drained; stop the host cleanly, or `Flush()` and dispose the `PendoMcpServer`. |

---

## Custom event properties on tool calls

Add this only when the user asks to split their MCP analytics by something
only their server knows about a call: a project, a tenant, a plan. The
default wiring has none. The host registers one function on the wrapper; the
SDK calls it once per tool call, before the handler, and sends what it
returns as `eventProperties` on every event of that call (the four tool-call
events, or the one `missing_capability` event of `get_additional_tools`).
Returning nothing sends none.

| SDK | Register it with | The function |
|-----|------------------|--------------|
| Python | `PendoMCPServer(..., event_properties=fn)` | Takes a `pendo_sdk.ToolCallView` (`tool_name`, `arguments`, `meta`, `conversation_id`, `caller_agent`, `request`) and returns a dict, or `None` for none. A plain function: an `async def` returns a coroutine, not a dict. |
| TypeScript | `eventProperties` on `initMcp()` / `new PendoMCPServer({...})` | Takes a `ToolCallView` (`toolName`, `arguments`, `meta`, `conversationId`, `callerAgent`, `extra`) and returns a plain object, or `undefined` for none. Synchronous: an `async` function records no properties. A `BigInt`, `Map`, `Set` or non-finite number anywhere in it drops the whole object. |
| Go | `gosdk.WithEventPropertiesFunc(fn)` on `gosdk.Instrument` | `func(ctx context.Context, call gosdk.CallView) map[string]any` (`ToolName`, `Arguments`, `Meta`, `ConversationID`, `CallerAgent`, `Request`), `nil` for none. Must be safe for concurrent use. Numbers in `Arguments` are `json.Number`. |
| Java | `PendoConfig.Builder.eventPropertiesResolver(fn)` (starter: in the `PendoConfigCustomizer` bean) | `Function<RequestContext, Map<String, Object>>`, the same `RequestContext` the identity resolvers get (`toolName()`, `arguments()`, `meta()`, `conversationId()`, `callerAgent()`, `transportAttribute(key)`), `null` for none. One value of an unsupported type (a `UUID`, an enum, an `Instant`, a record) drops the whole map: convert it with `toString()` first. |
| .NET | `options.EventPropertiesResolver` | `Func<RequestContext, IReadOnlyDictionary<string, object?>?>`, the same `RequestContext` the identity resolvers get, `null` for none. `Meta` may be `null`, and `Arguments["x"]` throws when the client left the argument out: use `TryGetValue`. |

```ts
import { initMcp, type ToolCallView } from "pendo-server-sdk";

initMcp({
  server,
  apiKey: "<app api key>",
  agentId: "<AA agent id>",
  eventProperties: (call: ToolCallView) => {
    const projectId = call.arguments.projectId;
    return typeof projectId === "string" ? { projectId } : undefined;
  },
});
```

Rules that hold in all five:

- **Read, don't work.** The function runs on the tool-call path with no
  timeout, so keep it to reading what it is given (arguments, `_meta`, a
  header). Several calls can be in flight at once, so it must not depend on
  shared mutable state. The arguments it sees never hold the intent argument
  (`user_intent`).
- **A failure costs the properties, never the call.** A function that throws,
  a value JSON cannot encode, or more than 25,600 bytes of JSON records the
  call without properties (never trimmed) and warns once per kind.
- **Strings are blanked while message content is withheld** (the agent's
  setting is off in Pendo, or the local switch is on): every string value
  arrives as `""`; numbers and booleans are kept. Strings are also redacted
  like any other content, by the redaction classes enabled for the agent in
  Pendo and by any local rules, so an id sent as a string that looks like a
  date, an amount or `NN-NNNNNNN` can arrive as a token. Send an id that
  must survive as a number. Never put message text in them.
- **Python and TypeScript:** once the function is registered it is the only
  source of `eventProperties` for the server's events; values set through
  `set_identity(event_properties=...)` / `setIdentity({ eventProperties })`
  no longer reach them.

Each SDK's own docs have the full rules: the Python README ("Custom event
properties", "On MCP tool calls"), `docs/typescript-sdk-guide.md` ("Custom
event properties on tool calls"), and the Go README, the Java README and
.NET `docs/install.md` under that same heading.

---

## What the instrumentation does (explain to the user)

Across all five SDKs, tool calls are intercepted and recorded:

- **`tools/list`** — every SDK injects a required `user_intent` string
  parameter into every tool schema, so the AI client explains why it's
  calling. Tool schemas are otherwise unchanged.
- **`tools/call`** — times the call, strips the injected parameter before
  the real handler runs, and emits `prompt` / `tool_request` /
  `tool_response` / `agent_response` events. Handler behavior is untouched.
- Every SDK also advertises a virtual `get_additional_tools` tool that
  records capability gaps as `missing_capability` events.
- **Redaction happens in-process too.** Before an event leaves the process,
  every SDK redacts it with the redaction classes enabled for the agent in
  Pendo, plus any local rules the user passed. So prompts, replies, tool
  arguments, tool output, error messages and `eventProperties` can show
  `[EMAIL_REDACTED]`/`[DATE_REDACTED]`-style tokens, on top of the
  server-side tokens (`[city_1]`). That is correct behavior, not data loss; to
  keep a value, turn its class off in the agent's settings in Pendo. The
  classes arrive with the SDK's first settings fetch, so the first calls of a
  process can go out without them; local rules always apply.

Where the hook sits differs. Python, TypeScript, Go and .NET wrap the
request-handler layer (.NET through the server's request filters), so tools registered after the wrapper is constructed
are instrumented too. Java wraps each tool *specification* (the MCP Java SDK
has no `tools/list` hook), so a tool must go through `wrap` / `wrapAll` to be
seen — including tools added later with `addTool`. The Spring AI starter does
that wrapping for the tools Spring AI registers.

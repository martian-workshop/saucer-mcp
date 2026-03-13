# Architecture Overview

## The Saucer Ecosystem

Saucer.MCP is part of the Saucer library family. The tools layer is shared across all Saucer components.

```
┌─────────────────────────────────────────────────────┐
│                 Your Application                    │
├────────────────────────┬────────────────────────────┤
│     Saucer.AI          │      Saucer.MCP            │
│                        │                            │
│  Orchestration         │  MCP Server                │
│  LLM Providers         │  JSON-RPC Dispatch         │
│  Session Context       │  Protocol Handling          │
│  Observers             │  HTTP Transport             │
├────────────────────────┴────────────────────────────┤
│              Saucer.AI (Tools Layer)                │
│                                                     │
│  [AgentToolService] / [AgentTool] / [ToolParam]     │
│  AgentToolScanner, AgentToolRegistry, IAgentTools    │
│  MCP Schema Generation                              │
└─────────────────────────────────────────────────────┘
```

[Saucer.AI](https://github.com/martian-workshop/Saucer.AI) owns the tool system — scanning, registration, schema generation, and invocation. Saucer.MCP consumes `IAgentTools` to expose those same tools over the MCP protocol. Saucer.AI.Extensions provides the `AddAgentTools()` DI registration that both sides share.

## Saucer.MCP Layers

Saucer.MCP itself has two layers:

### Saucer.MCP (Core)

The protocol engine. Transport-agnostic.

- **`McpDispatcher`** — Routes JSON-RPC messages to the appropriate handler. Handles `initialize`, `ping`, `tools/list`, and `tools/call`. Delegates tool invocation to `IAgentToolInvoker` (from Saucer.AI). Knows nothing about HTTP.
- **JSON-RPC** — Message parsing, serialization, and error codes per the JSON-RPC 2.0 specification.
- **Protocol types** — `McpServerInfo`, `McpServerCapabilities`, `McpToolDefinition`, content types.

### Saucer.McpServer (ASP.NET Integration)

The transport and DI layer.

- **`AddMcp(role, endpoint)`** — Registers a keyed `McpDispatcher` with the service collection. Returns a fluent builder for configuration.
- **`McpServiceBuilder`** — Fluent API for configuring version, instructions, and tool assignments.
- **`UseMcp()`** — Discovers all registered builders and maps POST endpoints on the ASP.NET pipeline.
- **`McpHttpHandler`** — Thin adapter that reads the HTTP request body, passes it to the dispatcher, and writes the response. The entire HTTP concern is contained here.

## Request Flow

```
MCP Client
    │
    ▼
HTTP POST /mcp/code
    │
    ▼
McpHttpHandler
    ├── Read request body
    ├── Parse JSON-RPC message
    ├── Resolve keyed McpDispatcher("CodeAnalysis")
    │       │
    │       ├── Route by method name
    │       │     initialize → return capabilities + instructions
    │       │     tools/list → return tool definitions
    │       │     tools/call → invoke tool via IAgentToolInvoker
    │       │
    │       └── Return JSON-RPC response
    ├── Serialize response
    └── Write HTTP response
```

## Design Decisions

- **Transport-agnostic core** — The dispatcher handles protocol logic without knowing how messages arrive. This makes it straightforward to add transports beyond HTTP (SSE, WebSocket, stdio) without changing protocol code.
- **Keyed services for multi-server** — Each MCP server instance is a keyed `McpDispatcher`. Standard .NET DI, no custom registries.
- **Two-layer tool registration** — Tools are registered globally, then assigned to specific servers. This avoids duplication and makes it clear which tools are available where.
- **Content-level tool errors** — Tool execution failures are returned as `isError: true` content, not JSON-RPC protocol errors. This follows the MCP specification and lets the client handle tool failures gracefully.

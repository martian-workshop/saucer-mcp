# Saucer.MCP

**A lightweight MCP server library for .NET — expose your tools over the Model Context Protocol with a few lines of code**

[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-blue.svg)](LICENSE)
[![.NET 8+](https://img.shields.io/badge/.NET-8.0+-512BD4)](https://dotnet.microsoft.com/)

## What is Saucer.MCP?

Saucer.MCP is a library for hosting [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) servers in .NET applications. It lets you expose tools to AI clients — Claude, Cursor, Windsurf, or any MCP-compatible client — using the same attribute-based tool system as [Saucer.AI](https://github.com/martian-workshop/Saucer.AI).

Register an MCP server, point it at your tools, and call `UseMcp()`. That's it.

## Shared Tool System

Saucer.MCP and [Saucer.AI](https://github.com/martian-workshop/Saucer.AI) share the same `[AgentTool]` system. A tool defined with `[AgentToolService]` and `[AgentTool]` attributes can be:

- **Executed locally** by a [Saucer.AI](https://github.com/martian-workshop/Saucer.AI) orchestrator in-process
- **Exposed over MCP** to external AI clients via Saucer.MCP
- **Packaged in a shared library** and consumed by either

This means you can develop and test tools locally against a Saucer.AI orchestrator, then expose them over MCP without changing a line of tool code. Or do both at the same time — the same tool class serves local orchestration and external MCP clients simultaneously.

```
┌──────────────────────────────────────────┐
│          [AgentToolService]              │
│          [AgentTool] methods             │
│                                          │
│   Write once. Test locally.              │
│   Deploy anywhere.                       │
├─────────────────┬────────────────────────┤
│                 │                        │
│  Saucer.AI      │  Saucer.MCP            │
│  Local in-proc  │  MCP over HTTP         │
│  orchestration  │  for external clients  │
│                 │                        │
└─────────────────┴────────────────────────┘
```

## Key Features

- **Simple setup** — `AddMcp()` to register, `UseMcp()` to map endpoints. Standard ASP.NET Core patterns.
- **Attribute-based tools** — Same `[AgentTool]` / `[ToolParam]` system as [Saucer.AI](https://github.com/martian-workshop/Saucer.AI). No separate tool definitions needed.
- **Multiple servers per host** — Register multiple MCP server instances on the same application, each with its own endpoint, tools, and instructions. Uses .NET keyed services.
- **Composable toolsets** — Assign all registered tools or specific tool service classes to each MCP server.
- **Dynamic instructions** — Provide static text, load from a file, or generate instructions dynamically at initialize time with a factory function.
- **Transport-agnostic dispatcher** — The core `McpDispatcher` handles JSON-RPC routing and tool invocation with no knowledge of HTTP. The ASP.NET layer is a thin transport adapter.
- **MCP protocol compliant** — Implements `initialize`, `ping`, `tools/list`, and `tools/call` per the MCP specification.
- **Tool portability** — Tools live in your code, not in the server. Package them in a class library, reference it from multiple hosts, and expose them locally or over MCP as needed.

## System Requirements

- **.NET** 8.0 or later
- **OS Support**: Windows, macOS, Linux

## Installation

*Saucer.MCP is an internal framework used by The Martian Workshop and its partners. Source code is not currently distributed.*

## Quickstart

### 1. Basic MCP Server

The simplest setup: define tools, register an MCP server, map the endpoint.

#### Define tools

```csharp
using Saucer.AI.Tools.Attributes;

[AgentToolService("Code Analysis")]
public class CodeAnalysisTools
{
    [AgentTool(
        Name = "get_classes",
        Description = "Lists all classes in a project.")]
    public async Task<IEnumerable<ClassInfo>> GetClassesAsync(
        [ToolParam(Description = "The project name")] string project)
    {
        // Your analysis logic here
    }

    [AgentTool(
        Name = "find_references",
        Description = "Finds all references to a symbol.")]
    public async Task<IEnumerable<Reference>> FindReferencesAsync(
        [ToolParam(Description = "The fully qualified symbol name")] string symbol)
    {
        // Your search logic here
    }
}
```

#### Register and run

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register agent tools from this assembly
builder.Services.AddAgentTools()
    .FromEntryAssembly();

// Register an MCP server at /mcp with all tools
builder.Services.AddMcp("MyServer", "/mcp")
    .WithVersion("1.0.0")
    .WithInstructions("Code analysis tools for exploring .NET solutions.")
    .WithAgentTools();

var app = builder.Build();

// Map MCP endpoints
app.UseMcp();

app.Run();
```

That's a working MCP server. Point any MCP client at `http://localhost:5000/mcp` and it can discover and call your tools.

### 2. Multiple MCP Servers

A single host can serve multiple MCP server instances, each with different tools and instructions.

```csharp
// Register tools
builder.Services.AddAgentTools()
    .FromEntryAssembly();

// Server 1: Code analysis tools
builder.Services.AddMcp("CodeAnalysis", "/mcp/code")
    .WithVersion("1.0.0")
    .WithInstructions("Tools for analyzing .NET source code.")
    .WithAgentToolset<CodeAnalysisTools>();

// Server 2: Deployment tools
builder.Services.AddMcp("Deployment", "/mcp/deploy")
    .WithVersion("1.0.0")
    .WithInstructions("Tools for managing deployments and releases.")
    .WithAgentToolset<DeploymentTools>();

var app = builder.Build();
app.UseMcp();  // Maps both /mcp/code and /mcp/deploy
```

Each server advertises only its assigned tools. Clients connecting to `/mcp/code` see code analysis tools; clients connecting to `/mcp/deploy` see deployment tools.

### 3. Dynamic Instructions

For servers that need context-aware instructions — for example, when the same server binary serves different solutions — use an instructions factory:

```csharp
builder.Services.AddMcp("Analysis", "/mcp/analysis")
    .WithVersion("1.0.0")
    .WithInstructions(options =>
    {
        // Generate instructions based on the server's current state
        var serverName = options.ServerInfo.Name;
        return $"{serverName} provides semantic code analysis tools. " +
               $"Use get_classes to explore project structure and " +
               $"find_references to trace symbol usage.";
    })
    .WithAgentTools();
```

Or load from a file:

```csharp
builder.Services.AddMcp("Analysis", "/mcp/analysis")
    .WithVersion("1.0.0")
    .WithInstructionsFile("Instructions/AnalysisServer.md")
    .WithAgentTools();
```

### 4. Shared Tools — Local and MCP Together

The same tool classes can serve both a Saucer.AI orchestrator and an MCP server in the same application:

```csharp
// Register tools once
builder.Services.AddAgentTools()
    .FromEntryAssembly();

// Use them in a Saucer.AI orchestrator (local, in-process)
builder.Services.AddSaucerAI()
    .WithAnthropic("Anthropic", options => { /* ... */ });

builder.Services.AddOrchestrationService("Assistant")
    .WithSystemPrompt("You are a helpful assistant.")
    .WithDefaultLlm("Anthropic")
    .WithContextStore()
    .WithAgentTools();  // Same tools, executed locally

// AND expose them over MCP for external clients
builder.Services.AddMcp("MyServer", "/mcp")
    .WithVersion("1.0.0")
    .WithInstructions("Assistant tools available over MCP.")
    .WithAgentTools();  // Same tools, exposed over MCP

var app = builder.Build();
app.UseMcp();
app.Run();
```

No duplication. The tools are defined once, registered once, and available through both channels.

## Where to Go Next

- [Configuration Guide](docs/configuration.md) — Server options, instructions, and builder methods
- [Tool Portability](docs/tool-portability.md) — Shared libraries, local vs MCP, development workflow
- [Multi-Server Hosting](docs/multi-server.md) — Running multiple MCP servers on one host
- [Architecture Overview](docs/architecture.md) — Protocol layers, dispatcher design, and the Saucer ecosystem

## About

Saucer.MCP is built and maintained by [The Martian Workshop](https://www.martianworkshop.com).

## License

Saucer.MCP is proprietary software developed by [The Martian Workshop](https://www.martianworkshop.com). All rights reserved.

Licensing is available for partners and collaborators. For inquiries, please reach out through [martianworkshop.com](https://www.martianworkshop.com).


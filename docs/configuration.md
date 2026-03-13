# Configuration Guide

## Registering an MCP Server

`AddMcp` registers a named MCP server instance with a role and endpoint:

```csharp
builder.Services.AddMcp("MyServer", "/mcp")
    .WithVersion("1.0.0")
    .WithInstructions("Tools for code analysis.")
    .WithAgentTools();
```

The role is the server's identity — it's used as the service key for keyed DI and as the default server name returned during `initialize`.

## Builder Methods

| Method | Description |
|---|---|
| `WithVersion(string)` | Server version returned during initialize |
| `WithInstructions(string)` | Static instructions text |
| `WithInstructions(Func<McpServerOptions, string>)` | Factory for dynamic instructions at initialize time |
| `WithInstructionsFile(string)` | Load instructions from a file |
| `WithAgentTools()` | Expose all registered tool services |
| `WithAgentToolset<T>()` | Expose only a specific `[AgentToolService]` class |
| `WithAgentToolsFromAssembly(Assembly)` | Expose all tool categories found in an assembly |

## Mapping Endpoints

After registration, call `UseMcp()` to map the HTTP endpoints:

```csharp
var app = builder.Build();
app.UseMcp();  // Maps POST endpoints for all registered MCP servers
```

`UseMcp()` discovers all registered `McpServiceBuilder` instances and maps a POST route for each one. Each endpoint handles the full MCP protocol — `initialize`, `ping`, `tools/list`, and `tools/call`.

## Server Options

`McpServerOptions` holds the configuration consumed by the dispatcher:

| Property | Default | Description |
|---|---|---|
| `ServerInfo.Name` | `"Saucer.Mcp"` | Server name returned during initialize |
| `ServerInfo.Version` | `"1.0.0"` | Server version |
| `ProtocolVersion` | `"2025-11-25"` | MCP protocol version |
| `Instructions` | `null` | Instructions text for the client |
| `InstructionsFactory` | `null` | Dynamic instructions generator (takes precedence over static text) |
| `Endpoint` | `"/mcp"` | HTTP endpoint path |

## Instructions

Instructions tell the MCP client how to use your server. They're returned in the `initialize` response and typically describe the available tools and how to use them effectively.

Three ways to provide them:

```csharp
// Static text
.WithInstructions("Use get_classes to list classes in a project.")

// From a file (supports markdown)
.WithInstructionsFile("Instructions/ServerGuide.md")

// Dynamic factory — called at initialize time
.WithInstructions(options =>
{
    return $"{options.ServerInfo.Name} provides analysis tools. Version {options.ServerInfo.Version}.";
})
```

The factory approach is useful when a single server binary hosts multiple solution contexts, and each needs different instructions based on the loaded data.

## Tool Registration

Tools must be registered globally before they can be assigned to MCP servers:

```csharp
// Step 1: Register tools (global)
builder.Services.AddAgentTools()
    .FromEntryAssembly();

// Step 2: Assign tools to an MCP server
builder.Services.AddMcp("MyServer", "/mcp")
    .WithAgentTools();  // All tools
    // or
    .WithAgentToolset<SpecificTools>();  // Specific tool service
```

This two-layer design separates tool discovery from tool assignment. Tools are scanned once and can be shared across multiple MCP servers (or with [Saucer.AI](https://github.com/martian-workshop/Saucer.AI) orchestrators) with different subsets assigned to each.

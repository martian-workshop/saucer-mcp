# Multi-Server Hosting

A single .NET application can host multiple MCP server instances. Each server has its own endpoint, tool set, and instructions.

## Registration

```csharp
// Register all tools globally
builder.Services.AddAgentTools()
    .FromEntryAssembly();

// Code analysis server
builder.Services.AddMcp("CodeAnalysis", "/mcp/code")
    .WithVersion("1.0.0")
    .WithInstructions("Semantic code analysis tools for .NET solutions.")
    .WithAgentToolset<CodeAnalysisTools>()
    .WithAgentToolset<DependencyTools>();

// Build and deployment server
builder.Services.AddMcp("DevOps", "/mcp/devops")
    .WithVersion("1.0.0")
    .WithInstructions("Build, test, and deployment management tools.")
    .WithAgentToolset<BuildTools>()
    .WithAgentToolset<DeploymentTools>();

// Admin server with all tools
builder.Services.AddMcp("Admin", "/mcp/admin")
    .WithVersion("1.0.0")
    .WithInstructions("Full access to all available tools.")
    .WithAgentTools();  // Everything

var app = builder.Build();
app.UseMcp();  // Maps all three endpoints
```

## How It Works

Each `AddMcp()` call registers a `McpServiceBuilder` and a keyed `McpDispatcher`. `UseMcp()` discovers all builders and maps a POST route for each endpoint.

When a client connects to `/mcp/code`, it gets the `CodeAnalysis` dispatcher — which only knows about `CodeAnalysisTools` and `DependencyTools`. A client connecting to `/mcp/admin` gets everything.

The dispatchers are independent. They don't share state, and each responds to `tools/list` with only its assigned tools.

## Use Cases

- **Role-based access** — Different tool sets for different audiences (developers vs. admins vs. CI/CD pipelines)
- **Multi-project hosts** — One binary serving MCP for multiple solutions or domains, each with its own endpoint and instructions
- **Gradual rollout** — Expose stable tools on one endpoint while testing new tools on another

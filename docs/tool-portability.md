# Tool Portability

The most powerful aspect of the Saucer tool system is that tools are just C# classes. They don't belong to an MCP server or an orchestrator — they belong to your codebase. Where and how they're exposed is a deployment decision, not a code decision.

## One Tool, Multiple Channels

A tool defined with `[AgentToolService]` and `[AgentTool]` can be:

| Channel | How | When |
|---|---|---|
| **Local orchestration** | Saucer.AI `WithAgentTools()` | In-process, fastest, full .NET context |
| **MCP server** | Saucer.MCP `WithAgentTools()` | External AI clients (Claude, Cursor, etc.) |
| **Both simultaneously** | Register tools once, assign to both | Same app serves local and remote AI |

## Shared Library Pattern

Package your tools in a class library:

```
MyCompany.Tools/
├── MyCompany.Tools.csproj
├── InventoryTools.cs        [AgentToolService("Inventory")]
├── CustomerTools.cs         [AgentToolService("Customers")]
└── AnalyticsTools.cs        [AgentToolService("Analytics")]
```

Reference the library from any host:

```csharp
// In an MCP server host
builder.Services.AddAgentTools()
    .FromAssembly(typeof(InventoryTools).Assembly);

builder.Services.AddMcp("InventoryServer", "/mcp/inventory")
    .WithAgentToolset<InventoryTools>();
```

```csharp
// In a web application with [Saucer.AI](https://github.com/martian-workshop/Saucer.AI)
builder.Services.AddAgentTools()
    .FromAssembly(typeof(InventoryTools).Assembly);

builder.Services.AddOrchestrationService("Assistant")
    .WithDefaultLlm("Anthropic")
    .WithAgentToolset<InventoryTools>()
    .WithAgentToolset<CustomerTools>();
```

Same tool code, different hosts, different subsets. The tools don't know or care how they're being invoked.

## Development Workflow

This architecture supports a natural development cycle:

1. **Develop tools locally** — Write `[AgentTool]` methods in your application. Test them through a [Saucer.AI](https://github.com/martian-workshop/Saucer.AI) orchestrator with fast, in-process execution.

2. **Expose over MCP** — When tools are ready for external consumption, add `AddMcp()` to your host. No tool code changes.

3. **Extract to a library** — When tools need to be shared across applications, move them to a class library. Both the original app and new consumers reference the library.

4. **Mix and match** — Some tools stay local-only (sensitive operations). Some are MCP-only (external integrations). Some are both. The assignment is per-server configuration, not per-tool code.

## Constructor Injection

Tools use standard constructor injection regardless of how they're invoked:

```csharp
[AgentToolService("Customer Tools")]
public class CustomerTools
{
    private readonly ICustomerService _customers;
    private readonly ILogger<CustomerTools> _logger;

    public CustomerTools(ICustomerService customers, ILogger<CustomerTools> logger)
    {
        _customers = customers;
        _logger = logger;
    }

    [AgentTool(Name = "find_customer", Description = "Finds a customer by ID.")]
    public async Task<Customer> FindCustomerAsync(
        [ToolParam(Description = "The customer ID")] string customerId)
    {
        return await _customers.FindAsync(customerId);
    }
}
```

The DI container resolves dependencies the same way whether the tool is called by a local orchestrator or an MCP client. Your tool code never needs to know which channel invoked it.

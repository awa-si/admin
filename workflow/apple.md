# Apple MCP command — provider selection

scope: mcp_apple_command
read_when: use_apple
owner: awa-si/admin/command.txt#mcp_apple
inherits: awa-si/admin/workflow/mcp.md
provider: AWA MCP apple_exec|apple_capabilities
technical_owner: awa-si/awa/mcp/docs/interfaces/apple.md

## Selection

- Triggered only by the exact `use apple` command.
- Resolve the current registered `apple_exec` schema with `mcp_model` when needed. Use `apple_capabilities` for Mail/Calendar discovery only when relevant.
- Treat selection as current-conversation routing context, not a persisted account change or an operation.
- On a separate substantive request, use only registered service/operation/payload arguments and the provider's current admission and permission gates. Other Apple/iCloud plugin workflows remain owned by their connected plugins when separately selected.

## Authorization and result

- This command authorizes read-only provider discovery, not `apple_exec` invocation, account switching, message sending, calendar changes, or other side effects.
- A later operation needs explicit task intent and independent provider admission; reconcile uncertain effects before retrying.
- Report selected provider and actual discovered availability; never claim an operation ran from selection alone.

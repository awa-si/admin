# Microsoft MCP command — provider selection

scope: mcp_microsoft_command
read_when: use_microsoft|ms
owner: awa-si/admin/command.txt#mcp_microsoft
inherits: awa-si/admin/workflow/mcp.md
provider: AWA MCP microsoft_exec|microsoft_capabilities
technical_owner: awa-si/awa/mcp/docs/interfaces/microsoft.md

## Selection

- Triggered only by the exact `use microsoft` or `ms` command.
- Resolve the current registered `microsoft_exec` schema with `mcp_model` when needed. Use `microsoft_capabilities` for service/operation discovery only when relevant.
- Treat selection as current-conversation routing context, not a persisted account change or an operation.
- On a separate substantive request, use only registered service/operation/payload arguments and the provider's current admission and permission gates.

## Authorization and result

- This command authorizes read-only provider discovery, not `microsoft_exec` invocation, account switching, mail/calendar changes, or other side effects.
- A later operation needs explicit task intent and independent provider admission; reconcile uncertain effects before retrying.
- Report selected provider and actual discovered availability; never claim an operation ran from selection alone.

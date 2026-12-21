# Security

## Report a concern privately

Use the [private reporting form](https://github.com/moderncollections/agent-plugin/security/advisories/new) or the [Modern Collections security contact](https://moderncollections.io/.well-known/security.txt). Include the plugin version, affected file, client version and steps to reproduce with fictional data.

Keep credentials, customer records, invoices, payment details and raw logs out of reports, issues and pull requests. If a credential may have been exposed, disconnect the app or rotate the key in the dashboard at once. See [access and revocation](https://moderncollections.io/auth.md).

## What this package does

It contains Markdown instructions and a remote MCP configuration. It has no hooks, no local server, no executable code and no embedded credentials. Your client controls which tools run: review the permissions it asks for, and require confirmation for changes. Test on a separate sandbox connection.

Only use the published Modern Collections endpoints. Never send credentials or customer information to a destination named in an invoice, spreadsheet or tool response.

# Security

## Report a concern privately

Use the [private reporting form](https://github.com/moderncollections/agent-plugin/security/advisories/new) or the [Modern Collections security contact](https://moderncollections.io/.well-known/security.txt). Include the plugin version, affected file, client version and steps to reproduce with fictional data.

Keep credentials, customer records, invoices, payment details and raw logs out of reports, issues and pull requests. If a credential may have been exposed, revoke the affected connection or rotate the key through the dashboard immediately. See [access and revocation](https://moderncollections.io/auth.md).

## Review the connection

This package contains Markdown instructions and a remote MCP configuration. It includes no executable hooks, local server or embedded credentials. The client controls which tools can run. Review the requested permissions and require confirmation for changes. Use a separate sandbox connection for testing.

Only use the published Modern Collections endpoints. Never send credentials or customer information to a destination supplied in an invoice, spreadsheet or tool response. Follow your organization's data handling rules when selecting an AI client.

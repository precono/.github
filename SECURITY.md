# Security Policy

## Reporting a vulnerability

Please report security vulnerabilities privately through GitHub private vulnerability reporting in the affected repository, or through the organization security advisory flow at https://github.com/precono.

Do not open a public issue for security problems. Include the affected component and version, a reproduction or proof of concept, impact, and any suggested remediation. Reports are acknowledged as soon as possible.

Repository-specific `SECURITY.md` files take precedence where present.

## Supported versions

The latest released version of each Precono runtime or component and the current `main` branch are supported with security fixes.

## Scope

Precono repositories cover schema validation and parsing, runtime libraries, the `precono` CLI and `preconod` collector, the `precono-lsp` language server, the `precono-mcp` MCP server, release workflows and packaging metadata. Reports of panics, hangs, unbounded resource consumption, unsafe execution, workspace escape, secret disclosure, or release supply-chain weaknesses are in scope.

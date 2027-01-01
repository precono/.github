# Precono

**One herald for every message.** Precono (Latin *praeco*, herald) is the
shared core data model for harmonized **diagnostics** and **logging channels**
in multi-library toolchains: one JSON Schema contract (0.3.0), per-library
profiles, and five runtimes validated against the same conformance vectors.

## What it is used for

- **Standardized library diagnostics** — typed `Diagnostic` objects with
  namespaced codes, locations, safe fixes and profile ownership instead of
  free-form strings.
- **CI normalization and gating** — run linters, compilers and custom checks,
  ingest SARIF or GitHub annotations, isolate new findings with baselines and
  changed-file scoping, and project to annotations, SARIF, JUnit, Checkstyle,
  Code Climate or agent summaries.
- **Agent and editor integration** — `precono-mcp` exposes schema-grounded
  tools, budgeted context and consent-gated safe repair; `precono-lsp` and the
  VS Code extension provide live diagnostics and quickfixes.
- **Logging channels and telemetry routing** — declare channels, apply policy
  and classification boundaries, and export to JSONL or OTLP.
- **Classification, redaction and provenance** — public-through-secret labels,
  redaction, content keys, baselines, provenance and in-toto/SLSA-style
  attestations.
- **Interoperability** — imports and projects SARIF 2.1.0, LSP and OTLP
  without replacing those ecosystems.

## Who it is for

Library, linter, compiler and tool authors; CI, build and platform engineers;
AI-agent, editor and integration developers; observability, security and
compliance teams; and runtime implementers or standards maintainers.

## Quick start

```sh
# macOS / Linux installer (verifies SHA256SUMS)
curl -fsSL https://github.com/precono/precono-rs/releases/latest/download/install.sh | sh

# Homebrew
brew install precono/tap/precono

# Scoop (Windows)
scoop bucket add precono https://github.com/precono/scoop-bucket
scoop install precono

# From source
cargo install precono
```

Then scaffold and check a project:

```sh
precono init
precono doctor
precono run --all-checks --output precono.json
precono report --format agent --budget 400 precono.json
```

## Repositories

| Repository | Purpose |
|---|---|
| [precono-schema](https://github.com/precono/precono-schema) | Single source of truth: JSON Schema, enums, dictionary, profiles |
| [precono-testsuite](https://github.com/precono/precono-testsuite) | Shared cross-runtime conformance vectors |
| [precono-rs](https://github.com/precono/precono-rs) | Rust engine, `precono` CLI, `preconod`, `precono-lsp`, `precono-mcp` |
| [precono-ruby](https://github.com/precono/precono-ruby) | Ruby gem |
| [precono-python](https://github.com/precono/precono-py) | Python package |
| [precono-ts](https://github.com/precono/precono-ts) | TypeScript package and browser entry |
| [precono-go](https://github.com/precono/precono-go) | Go module and CLI |
| [precono-vscode](https://github.com/precono/precono-vscode) | VS Code extension |
| [precono-skills](https://github.com/precono/precono-skills) | Agent Skill for coding agents |
| [precono/homebrew-tap](https://github.com/precono/homebrew-tap) | Homebrew formula |
| [precono/scoop-bucket](https://github.com/precono/scoop-bucket) | Scoop manifest |
| [docs](https://github.com/precono/docs) | PS 0001 specification and conventions |
| [precono.github.io](https://github.com/precono/precono.github.io) | Website: [www.precono.org](https://www.precono.org/) |

## Documentation and security

- Website and guides: https://www.precono.org/
- Specification (PS 0001): https://www.precono.org/docs/
- MCP diagnostics convention (PS 0003): https://www.precono.org/docs/documents/mcp-diagnostics-convention.html
- Agent guides: https://www.precono.org/llms.txt and https://www.precono.org/llms-full.txt
- Security policy: report vulnerabilities privately through GitHub security advisories on the relevant repository; see each repository's `SECURITY.md`. Secret scanning, push protection, CodeQL and Dependabot security updates are enabled across the organization.
- Contributing: see [CONTRIBUTING.md](https://github.com/precono/.github/blob/main/CONTRIBUTING.md), [SUPPORT.md](https://github.com/precono/.github/blob/main/SUPPORT.md) and the [Code of Conduct](https://github.com/precono/.github/blob/main/CODE_OF_CONDUCT.md).

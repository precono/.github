# Contributing to Precono

Thanks for helping improve Precono — the shared diagnostics and logging-channel contract and its runtimes.

## Where things live

| Repository | Purpose |
|---|---|
| [`precono-schema`](https://github.com/precono/precono-schema) | JSON Schema 2020-12, vocabularies, dictionary and profile fragments — single source of truth |
| [`precono-testsuite`](https://github.com/precono/precono-testsuite) | Shared cross-runtime conformance vectors |
| [`precono-rs`](https://github.com/precono/precono-rs) | Rust engine, reference CLI, LSP, MCP server and `preconod` |
| [`precono-ruby`](https://github.com/precono/precono-ruby), [`precono-py`](https://github.com/precono/precono-py), [`precono-ts`](https://github.com/precono/precono-ts), [`precono-go`](https://github.com/precono/precono-go) | Runtime libraries |
| [`precono-vscode`](https://github.com/precono/precono-vscode) | VS Code extension |
| [`precono-skills`](https://github.com/precono/precono-skills) | Agent Skills |
| [`docs`](https://github.com/precono/docs) | PS 0001 specification (Metanorma AsciiDoc) |
| [`precono.github.io`](https://github.com/precono/precono.github.io) | www.precono.org website and NewsML-G2 feed |

## Cross-repository change flow

1. Change the schema in `precono-schema` and run `ruby scripts/validate_schema.rb`.
2. Add or update vectors in `precono-testsuite` and run `ruby scripts/check_vectors.rb`.
3. Update the `precono-schema` and `testsuite` submodule pointers and runtime code in every affected runtime, then run each runtime's test suite. Every runtime must pass every shared vector.
4. Update `docs/sources/precono-spec.adoc` when the contract changes.
5. Update the website only when public documentation or release notes need it.

Schema changes are additive within a minor version; `scripts/check_compat.rb` enforces this on pull requests. Do not remove or rename established fields, codes, symbols or profiles without an explicit compatibility plan.

## Development checks

Use the commands documented in each repository's `CLAUDE.md`/README; the common entry points are:

```sh
# Schema and testsuite
ruby precono-schema/scripts/validate_schema.rb
ruby precono-testsuite/scripts/check_vectors.rb

# Runtimes
cd precono-rs && cargo test
cd precono-ruby && bundle exec rspec
cd precono-python && python3 -m pytest -q
cd precono-ts && npm test
cd precono-go && go test ./...
```

## Pull requests

- Work from a branch and open a pull request; do not commit directly to `main`.
- Keep changes scoped, include tests for behaviour changes, and make sure CI and the CLA check pass.
- Do not include secrets, private data or unrelated generated files.
- Update documentation when behaviour or public interfaces change.

## Reporting security issues

Please follow the security policy in the affected repository or see [`SECURITY.md`](SECURITY.md). Do not open public issues for vulnerabilities.

## Code of conduct

Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

# atlas-to-kysely contributor guidance

Standalone Go CLI (`package main`, module `github.com/totto2727-org/atlas-to-kysely`) that generates `kysely-codegen`-compatible TypeScript interfaces from an Atlas SQLite `schema.hcl` without a database connection or the Atlas CLI. Read [README.md](README.md) for consumer setup and the canonical CLI reference.

## Repository structure

- `main.go`: CLI flag parsing (`--input`/`-i`, `--output`/`-o`, `--camel-case`), file/stdout I/O, and stderr diagnostics.
- `loader.go`: Database-free Atlas SQLite HCL parsing via `ariga.io/atlas/sql/sqlite.EvalHCLBytes`.
- `mapper.go`: Atlas and SQLite-affinity type mapping, nullability, and `Generated<T>` detection.
- `generator.go`: Kysely `CamelCasePlugin` transform, `localeCompare` ordering, key serialization, and interface rendering.
- `fixture/main/`: Representative `schema.hcl` and golden `generated.{camel,snake}.ts.fixture` files.
- `specs/schema-type-mapping.fsl`: Formal specification of SQL/Atlas type-to-TypeScript mapping rules.

## Development commands

Run from the repository root inside `nix develop` when pinned tools (Go 1.24, `golangci-lint`, `just`) are not already on `PATH`:

- `just fix` — Format Go code and apply supported `golangci-lint` fixes.
- `just check` — Verify formatting and run `golangci-lint` without modifying files.
- `just build` — Build `build/atlas-to-kysely`.
- `just test` — Run all Go tests with `-race`.
- `just ci` — Run `check`, `build`, and `test` in sequence.
- `nix build --no-link` / `nix flake check --all-systems --no-build` — Verify Nix package and flake evaluations when changing `flake.nix` or `package.nix`.

## Rules and invariants

- Keep this repository a standalone Go module; do not introduce Vite+, Bun, or JavaScript workspace tooling.
- Check every returned error and wrap errors with `%w` when adding context; keep `ParseHCLBytes`, `GenerateOptions`, and `GenerateKysely` internal to `package main`.
- Write output-file success diagnostics to stderr so generated TypeScript stays clean on stdout when `--output` is omitted.
- Preserve `kysely-codegen` compatibility (`CamelCasePlugin` default transform, `localeCompare` ordering, bare vs quoted keys) and keep `README.md`, `specs/schema-type-mapping.fsl`, and `fixture/main/generated.*.ts.fixture` synchronized with behavior changes.

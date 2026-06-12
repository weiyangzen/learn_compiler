# Research: sources/rustfmt/src/bin/main.rs

## Purpose
Implements the main `rustfmt` command-line binary: option parsing, operation selection, config loading, formatting dispatch, reporting, and exit codes.

## Important APIs/data structures
Defines `Operation`, `OperationError`, `HelpOp`, `GetOptsOptions`, `STABLE_EMIT_MODES`, and functions such as `make_opts`, `execute`, `determine_operation`, `format_string`, `format`, and conversion helpers for editions and emit modes.

## Control flow
`main` installs the rustc ICE hook, initializes tracing, builds getopts options, and exits with `execute`'s status. `execute` parses CLI options, computes `GetOptsOptions`, dispatches help/version/config/stdin/file formatting operations, and returns an exit code. File formatting loads config globally or per file and formats through `Session`.

## Dependencies
Depends on `rustfmt_nightly` APIs (`Config`, `Session`, `Input`, `EmitMode`, `CliOptions`, etc.), `getopts`, `anyhow`, `thiserror`, `term`, `tracing_subscriber`, and `rustc_driver`.

## Integration points
This is the primary rustfmt executable called directly and by `cargo-fmt`. It consumes config files, CLI overrides, stdin/files, and emits files/stdout/diffs/json/checkstyle depending on mode and channel.

## Risks
Nightly gating is compile-time via `CFG_RELEASE_CHANNEL`. The source as read contains duplicated `is_nightly` and stdin read lines plus a duplicated `nightly_only_test` attribute, which are suspicious compile/runtime hazards. CLI option definitions include duplicate `style-edition` registration text, which could affect option parsing.

## Test/build signals
Inline tests cover style edition precedence and defaults under nightly-only gating. Full validation requires building the rustfmt binary and running CLI/formatting tests across stable/nightly channels.

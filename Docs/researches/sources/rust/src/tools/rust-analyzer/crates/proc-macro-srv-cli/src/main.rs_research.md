# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/src/main.rs

## Purpose

Implements the standalone proc-macro server executable: validates that it is being invoked as rust-analyzer internals, parses CLI flags, prints version information, and starts the selected protocol main loop.

## Important APIs and Data Structures

Important pieces are `main`, `ProtocolFormatArg`, its `ValueEnum` implementation, and the non-`sysroot-abi` fallback `run`. CLI flags are `--format` with values `json-legacy` or `bidirectional-postcard-prototype`, and `--version`.

## Control Flow

`main` first requires `RUST_ANALYZER_INTERNALS_DO_NOT_USE`; without it, it prints warnings and exits with status 122. It parses args with clap, prints `rust-analyzer-proc-macro-srv <version>` for `--version`, otherwise wraps stdin/stdout and calls `main_loop::run` for the selected format.

## Dependencies

Depends on `clap`, `proc_macro_api::ProtocolFormat`, local `version`, and, with `sysroot-abi`, `proc_macro_srv_cli::main_loop::run`. Under `in-rust-tree`, it links rustc-private support.

## Integration Points

This binary is spawned by `proc-macro-api::process::mk_child`, which passes `--format` during negotiated postcard startup and sets the required internals environment variable.

## Risks

The executable intentionally refuses casual direct use. `ProtocolFormatArg` must stay synchronized with `ProtocolFormat::Display` in proc-macro-api, or client `--format` negotiation fails. Without `sysroot-abi`, the binary parses but cannot serve requests.

## Test and Build Signals

Signals include CLI `--version`, `--format` parsing, process spawn tests, and integration tests that bypass `main` but cover the same main loop behavior.

# Research: sources/rustfmt/src/cargo-fmt/main.rs

## Purpose
Implements the `cargo fmt` subcommand wrapper that discovers Cargo package targets and invokes rustfmt with appropriate editions and options.

## Important APIs/data structures
Defines `Opts` for clap parsing, `Verbosity`, `Target`, and `CargoFmtStrategy`. Important functions include `execute`, `rustfmt_command`, `convert_message_format_to_rustfmt_args`, `format_crate`, `get_targets*`, `run_rustfmt`, and `get_cargo_metadata`.

## Control flow
`execute` strips Cargo's inserted `fmt` argument, parses options, handles version/help passthrough, builds rustfmt args, maps `--message-format`, selects a target discovery strategy, and formats discovered targets. Targets are grouped by edition before invoking rustfmt.

## Dependencies
Uses `clap`, `clap_cargo`, `cargo_metadata`, std filesystem/process/env APIs, and an external rustfmt executable resolved from `RUSTFMT` or next to current executable.

## Integration points
Installed as Cargo's formatting frontend. It calls the main rustfmt binary, uses Cargo metadata for workspace/package/target discovery, and includes test modules from `src/cargo-fmt/test`.

## Risks
The read source has duplicated `rustfmt_args.push("--emit")` in JSON message-format conversion and duplicated `Ok(())` in recursive target discovery, while tests expect only one `--emit`. Target discovery uses `cargo metadata --offline` first and falls back online, so behavior depends on Cargo metadata availability.

## Test/build signals
Included tests cover clap option parsing, message format conversion, and target discovery across fixtures. End-to-end signal requires running `cargo fmt` against real Cargo projects.

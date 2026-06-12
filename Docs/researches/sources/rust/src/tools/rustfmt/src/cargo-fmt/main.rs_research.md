# Research: sources/rust/src/tools/rustfmt/src/cargo-fmt/main.rs

## Purpose
This file implements `cargo fmt`, the Cargo-facing wrapper that discovers package targets and invokes rustfmt on them with the correct editions and options.

## Important APIs/Data Structures
`Opts` defines the Clap CLI. `Verbosity`, `Target`, and `CargoFmtStrategy` model output mode, format targets, and package selection strategy. Key helpers include `convert_message_format_to_rustfmt_args`, `get_targets`, `get_targets_root_only`, `get_targets_recursive`, `get_targets_with_hitlist`, `run_rustfmt`, and `get_cargo_metadata`.

## Control Flow
`execute` removes Cargo's injected `fmt` argument, parses options, handles version/help passthrough, converts `--check` and `--message-format` to rustfmt args, validates manifest path, discovers targets via cargo metadata, groups targets by edition, and spawns rustfmt once per edition group.

## Dependencies
It depends on `clap`, `clap-cargo`, `cargo_metadata`, std process/filesystem APIs, and a sibling `rustfmt` binary or `RUSTFMT` environment override.

## Integration Points
Cargo invokes this binary as `cargo fmt`. The main rustfmt binary receives target paths plus edition and forwarded formatter arguments. Tests under `src/cargo-fmt/test` are compiled into this file under `cfg(test)`.

## Risks
Cargo metadata is first attempted offline and then online, so dependency resolution can vary by environment. Target equality is path-only, which intentionally deduplicates but can hide kind differences for shared source files.

## Test/Build Signals
Unit tests cover option parsing, message-format conversion, and target discovery. Integration scripts validate real `cargo fmt --all`, check mode, and post-format cargo tests.

# Research: sources/rust/library/compiler-builtins/crates/symbol-check/Cargo.toml

## Purpose

This manifest defines the `symbol-check` host tool used to inspect compiler-builtins archives and object files for link-safety properties.

## Important APIs/Data Structures

Runtime dependencies are `getopts`, `object`, `regex`, and `serde_json`. Dev dependencies are `assert_cmd`, `cc`, and `tempfile` for integration tests.

## Control Flow

Cargo builds a binary plus a build script that injects host and target environment variables. Tests build temporary objects and invoke the binary with `--check`.

## Dependencies

The crate relies on workspace object parsing, JSON parsing of Cargo messages, and C/Rust compilers for fixtures.

## Integration Points

It integrates with CI commands that run `symbol-check --build-and-check` around compiler-builtins builds and with direct object/archive checks.

## Risks

Changing dependency features can remove support for binary formats or CLI assertions. The tool is a host program even when checking cross-compiled artifacts.

## Test/Build Signals

Build and test signals are `cargo test -p symbol-check` plus CI invocations against target-specific compiler-builtins archives.

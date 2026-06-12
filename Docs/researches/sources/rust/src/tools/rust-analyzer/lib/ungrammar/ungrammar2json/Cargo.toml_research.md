# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/ungrammar2json/Cargo.toml

## Purpose
Defines a small binary crate that converts ungrammar input from stdin to JSON.

## Important APIs/data structures
Package `ungrammar2json` depends on `write-json` and the sibling `ungrammar` crate by path with version `1.1.0`.

## Control flow
Cargo builds a binary from `src/main.rs`; no features or test targets are declared.

## Dependencies
Runtime dependencies are `write-json = 0.1.1` and path dependency `ungrammar`.

## Integration points
Useful for tools that want a JSON representation of an ungrammar grammar without linking Rust code directly.

## Risks
The path dependency version differs from the parent crate manifest version, so publishing or workspace resolution needs care. The crate has no explicit workspace lints section.

## Test/build signals
Build with `cargo build`; runtime smoke signal is piping a valid `.ungram` file into the binary and receiving JSON.

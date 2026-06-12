# Research: sources/rust/src/tools/lld-wrapper/Cargo.toml

## Purpose
This manifest defines `lld-wrapper`, a small wrapper around bundled `rust-lld` that supplies the correct LLD flavor based on executable name.

## Important APIs/data structures
The package uses edition 2021 and dual MIT/Apache licensing. It has no external dependencies.

## Control flow
Cargo builds the default `src/main.rs` binary. Runtime behavior is entirely in the source file.

## Dependencies
Only the Rust standard library is required.

## Integration points
The wrapper is installed or symlinked under names such as `ld.lld`, `ld64.lld`, `lld-link`, and `wasm-ld` so compiler/linker invocations resolve to the right flavor.

## Risks
Because there are no external dependencies, compatibility risk is mostly platform behavior in process execution and executable naming.

## Test/build signals
Successful build verifies the manifest. Runtime signals come from invoking the wrapper under supported executable names and observing `rust-lld -flavor ...` behavior.

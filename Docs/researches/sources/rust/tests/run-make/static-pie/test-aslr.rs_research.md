# Research: sources/rust/tests/run-make/static-pie/test-aslr.rs

## Purpose
This Rust source fixture participates in the `static-pie` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 43 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `run_self`, `main`.
- Named types/constants/statics include `NUM_RUNS`.
- Imports or extern crates visible in the file: `std::process::Command`.
- Macro invocations visible in the file include `println!`, `eprintln!`.

## Control Flow
- Runtime starts at `main`, which usually delegates to fixture functions or performs a small assertion/link check.
- Macro expansion is part of the effective flow through `println!`, `eprintln!`.

## Dependencies
- Rust imports/extern crates: `std::process::Command`.

## Integration Points
- This file integrates with the `static-pie` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.

## Test/Build Signals
- Successful binary compilation/linking and any runtime assertion in `main` are the relevant signals.

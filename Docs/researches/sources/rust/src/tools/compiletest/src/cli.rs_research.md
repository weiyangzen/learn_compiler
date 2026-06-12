# Research: sources/rust/src/tools/compiletest/src/cli.rs

## Purpose
Provides the compiletest binary entry routine that performs early configuration checks, parses config, and starts the test runner. The source currently has 26 lines and 782 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Defines `pub fn main()` for the library-facing CLI entry. It calls `early_config_check`, `parse_config`, and `run_tests` from the crate root.

## Control Flow
The function reads process arguments/environment, performs terminal-aware setup as needed, constructs shared configuration, then dispatches to the runner. It is intentionally small so the bin target delegates through the library.

## Dependencies
Uses `std::env`, `std::io::IsTerminal`, `Arc`, and crate-level compiletest APIs.

## Integration Points
Called by `src/bin/main.rs`; forms the executable path for bootstrap and direct compiletest invocation.

## Risks
Because it is the first boundary from process state into structured config, argument/env handling changes can alter every test suite. Keeping this thin reduces risk.

## Test/Build Signals
Build with `cargo check -p compiletest`; behavior is exercised by any `./x test` path that invokes compiletest.

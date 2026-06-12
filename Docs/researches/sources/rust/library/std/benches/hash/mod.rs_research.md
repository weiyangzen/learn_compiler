# Research: sources/rust/library/std/benches/hash/mod.rs

## Purpose
This module groups hash collection benchmarks for the `stdbenches` target.

## Important APIs/Data Structures
It declares `mod map;` and `mod set_ops;`. There are no local benchmark functions or data structures in this file.

## Control Flow
During bench builds, Rust module loading pulls in the HashMap benchmarks from `map.rs` and HashSet operation benchmarks from `set_ops.rs`.

## Dependencies
It depends only on its two sibling modules. The parent `benches/lib.rs` enables the unstable bench harness and imports this module.

## Integration Points
This is the entry point for hash benchmarks under `std/benches`. It ties individual map and set benchmark files into `stdbenches`.

## Risks
Because this file is only an aggregator, missing or renamed module declarations would silently drop a benchmark group from the bench target.

## Test/Build Signals
Bench target compilation confirms both child modules are present. Runtime benchmark output is produced by the child modules.

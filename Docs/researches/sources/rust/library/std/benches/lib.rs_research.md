# Research: sources/rust/library/std/benches/lib.rs

## Purpose
This is the root of the standard library benchmark crate.

## Important APIs/Data Structures
It enables `#![feature(test)]`, imports `extern crate test`, excludes Miri with `#![cfg(not(miri))]`, and declares modules `hash`, `path`, and `time`.

## Control Flow
The bench harness discovers `#[bench]` functions inside declared modules. The top-level cfg prevents these benchmarks from running under Miri, where they would be too slow.

## Dependencies
It depends on the unstable `test` crate and on the benchmark modules in the same directory.

## Integration Points
`std/Cargo.toml` declares this as the `stdbenches` bench target with `test = true`. It aggregates collection, path, and time benchmarks.

## Risks
Using the unstable test harness is compiler-internal and not portable to stable Cargo. Adding modules here directly changes what `stdbenches` runs.

## Test/Build Signals
Successful bench target compilation verifies module inclusion. Runtime benchmark output comes from the child modules.

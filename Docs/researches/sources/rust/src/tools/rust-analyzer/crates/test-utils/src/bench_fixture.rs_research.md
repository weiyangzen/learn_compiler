# Research: sources/rust/src/tools/rust-analyzer/crates/test-utils/src/bench_fixture.rs

## Purpose
Generates or loads large Rust snippets for parser and analysis benchmarks.

## Important APIs/data structures
`big_struct` creates a 1,000-field register block. `big_struct_n` creates a configurable struct plus wrapper types. `glorious_old_parser` and `numerous_macro_rules` read benchmark data files under `bench_data`.

## Control flow
Generated fixtures are accumulated with `format_to!`. File fixtures compute paths from `project_root()` and read contents with `fs::read_to_string`.

## Dependencies
Depends on `std::fs`, `stdx::format_to`, and `crate::project_root`.

## Integration points
`syntax/src/tests.rs::benchmark_parser` uses `glorious_old_parser`; other benchmark tests can use the large struct and macro corpus.

## Risks
Missing bench data panics via `unwrap`. Large generated code can make tests expensive if used outside benchmark contexts.

## Test/build signals
Benchmark tests verify reads and expected parser behavior, typically gated by environment variables or benchmark harnesses.

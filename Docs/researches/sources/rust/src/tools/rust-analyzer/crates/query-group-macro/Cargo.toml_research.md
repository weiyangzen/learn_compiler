# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/Cargo.toml

## Purpose
This manifest defines the `query-group-macro` crate, a proc-macro crate used to mimic the old `#[salsa::query_group]` macro while rust-analyzer migrates to newer Salsa APIs. It publishes no doctests and is configured only as a procedural macro library.

## Important APIs/Data Structures
The primary exported artifact is a proc macro from the library target, enabled by `proc-macro = true`. The dependency set is intentionally narrow: `proc-macro2`, `quote`, and `syn` with `full`, `extra-traits`, and `visit-mut` features support parsing and token generation.

## Control Flow
Cargo builds this crate as a procedural macro library, then integration tests compile downstream test traits that import `query_group_macro::query_group`. There is no binary or build script control flow in this manifest.

## Dependencies
Runtime macro dependencies are `syn`, `quote`, and `proc-macro2`. Dev dependencies add `expect-test`, `salsa`, and `salsa-macros`, which exercise the generated code against real Salsa behavior.

## Integration Points
The crate integrates with workspace metadata for repository, authors, edition, license, and rust-version. It is consumed by rust-analyzer test code and likely by migration code that needs old query-group syntax to expand into new Salsa constructs.

## Risks
The manifest pins only broad major versions for parsing dependencies, so changes in `syn` behavior within compatible ranges can affect macro expansion. Because it is a proc-macro crate, compile failures in this manifest block all users of `#[query_group]`.

## Test/Build Signals
`doctest = false` means validation comes from integration tests under `tests/`. The `salsa` and `salsa-macros` dev dependencies are strong signals that test builds verify generated code compiles and behaves with the current Salsa runtime.

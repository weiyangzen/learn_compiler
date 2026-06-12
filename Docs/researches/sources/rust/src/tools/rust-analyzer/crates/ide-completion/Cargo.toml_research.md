# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/Cargo.toml

## Purpose
This manifest defines the `ide-completion` crate, the rust-analyzer component that computes completion items for user input.

## Important APIs/data structures
- The package is named `ide-completion` with workspace-managed repository, authors, edition, license, and Rust version.
- The library disables doctests with `doctest = false`.
- Runtime dependencies include `cov-mark`, `itertools`, `tracing`, `smallvec`, and local workspace crates `base-db`, `ide-db`, `stdx`, `syntax`, `hir`, and `macros`.
- Dev dependencies include `expect-test`, `test-utils`, and `test-fixture`.
- Features are `default = []` and `in-rust-tree = []`.

## Control flow
Cargo uses this file to resolve the crate as a workspace member, compile its library, enable optional features, and apply workspace lints. No procedural runtime control flow exists in the manifest itself.

## Dependencies
The key dependency boundary is explicit: comments state that the completions crate should depend only on the top-level `hir` package, with any lower-level HIR APIs reexported through `hir`. Completion logic also depends heavily on `syntax` and `ide-db`, and test code depends on fixture/expect helpers.

## Integration points
This manifest integrates `ide-completion` into the rust-analyzer workspace and exposes it to crates that build completion requests. The `in-rust-tree` feature is available for rust-tree-specific builds, while workspace lints keep the crate aligned with the broader repository.

## Risks
Adding direct dependencies on lower-level `hir-*` crates would violate the documented layering rule. Because doctests are disabled, examples in docs would not be validated here. Optional features are currently empty, so feature-gated behavior must be implemented carefully elsewhere.

## Test/build signals
`cargo test -p ide-completion` would compile this crate and run its many inline completion tests. `expect-test`, `test-utils`, and `test-fixture` indicate snapshot-style and fixture-driven test coverage.

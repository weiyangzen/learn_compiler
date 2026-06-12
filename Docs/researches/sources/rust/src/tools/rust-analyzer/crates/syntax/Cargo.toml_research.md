# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/Cargo.toml

## Purpose
This manifest defines the `syntax` crate, described as concrete syntax tree definitions for rust-analyzer.

## Important APIs/Data Structures
The manifest disables doctests for the library. It declares a default empty feature set and an `in-rust-tree` feature. Workspace lints are enabled.

## Control Flow
Cargo uses this file to compile the syntax crate and resolve its parser, rowan, string, hashing, tracing, and utility dependencies. There is no runtime control flow in the manifest itself.

## Dependencies
Runtime dependencies include `either`, `itertools`, `rowan`, `rustc-hash`, `rustc-literal-escaper`, `smol_str`, `triomphe`, `tracing`, `smallvec`, `parser`, and `stdx`. Dev-dependencies include `rayon`, `expect-test`, `rustc_apfloat`, and `test-utils`.

## Integration Points
The crate sits above `parser` and below higher rust-analyzer layers, exposing AST and syntax tree APIs used by `syntax-bridge` and other crates. The `in-rust-tree` feature supports alternate builds inside the Rust tree.

## Risks
Because `syntax` is a foundational crate, dependency changes can affect many downstream crates. Parser/syntax version skew would be especially risky because AST wrappers and syntax kinds must match parser output.

## Test/Build Signals
Compilation of this crate is the core build signal. Dev-dependencies indicate parser and AST tests use `expect-test`, parallel test support through `rayon`, and numeric literal checks through `rustc_apfloat`.

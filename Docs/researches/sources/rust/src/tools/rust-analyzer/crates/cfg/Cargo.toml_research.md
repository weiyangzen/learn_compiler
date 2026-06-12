# Research: sources/rust/src/tools/rust-analyzer/crates/cfg/Cargo.toml

## Purpose
This manifest defines the `cfg` crate, which parses, represents, evaluates, and explains Rust conditional compilation predicates for rust-analyzer.

## Important APIs/Data Structures
Manifest features are `default = []`, `syntax = ["dep:syntax"]`, `tt = ["dep:tt"]`, and `in-rust-tree = []`. The library disables doctests. Runtime dependencies include `rustc-hash`, `tracing`, optional `tt`, optional `syntax`, and `intern`.

## Control Flow
Consumers choose parser support through features. The `syntax` feature enables AST parsing from syntax nodes, while the `tt` feature enables token-tree parsing. Tests depend on both local syntax infrastructure and a self-dependency with `features = ["tt"]` to exercise token-tree parsing.

## Dependencies
Dev dependencies include `expect-test`, `oorandom`, `arbitrary`, `syntax-bridge`, and `syntax`. These support snapshot-like expectations and fuzz-style DNF construction tests.

## Integration Points
`base-db` depends on `cfg` with workspace features `tt` and `syntax` from the root dependency declaration. HIR and project model code use `CfgOptions`, `CfgExpr`, `DnfExpr`, and cfg diffs to decide active code and produce enable hints.

## Risks
Feature misconfiguration can remove required parsing paths for downstream crates. Because doctests are disabled, examples in documentation are not checked. The self-dependency in dev configuration must stay aligned with the crate path and feature names.

## Test/Build Signals
`cargo test -p cfg` validates parsing, DNF lowering, inactive explanations, enable hints, and randomized construction. `cargo check -p cfg --features syntax,tt` validates both optional parser front ends.

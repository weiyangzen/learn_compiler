# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/Cargo.toml

## Purpose
This manifest defines the `mbe` crate, rust-analyzer's implementation of `macro_rules` matching and expansion.

## Important APIs and Data Structures
The manifest disables doctests and describes the crate as handling `macro_rules` macros. Source-level APIs include declarative macro parsing and expansion, with the listed files covering benchmarks and the top-level expander.

## Control Flow
Cargo compiles the library with workspace metadata and lints. The `in-rust-tree` feature forwards to parser, token tree, span, intern, and syntax-bridge dependencies where needed.

## Dependencies
The crate depends on `cov-mark`, `rustc-hash`, `smallvec`, `arrayvec`, `ra-ap-rustc_lexer`, `salsa`, `bitflags`, and local crates `parser`, `tt`, `stdx`, `span`, `intern`, and `syntax-bridge`. Dev dependencies include `test-utils`, `expect-test`, and `syntax`.

## Integration Points
The crate is used by macro expansion infrastructure in rust-analyzer. Its feature flags and dependency versions must align with parser and token-tree crates.

## Risks
Macro expansion correctness depends on close coordination with parser, token-tree, and span representations. Feature mismatches in `in-rust-tree` builds can break rustc-tree integration.

## Test/Build Signals
`cargo test -p mbe` is the primary signal. Slow benchmark tests in `benchmark.rs` provide parse/expand regression checks when enabled.

# Research: sources/rust/src/tools/rust-analyzer/crates/tt/Cargo.toml

## Purpose
This manifest defines the `tt` crate, rust-analyzer's token-tree representation used as macro input and output. The crate is a library with doctests disabled.

## Important APIs/Data Structures
The manifest declares the optional `in-rust-tree` feature, which switches lexer imports to rustc-internal crates. Core dependencies support compact token storage, interned symbols, spans, text ranges, and hash/index data structures.

## Control Flow
Cargo builds this crate as part of the rust-analyzer workspace. With default features, it uses `ra-ap-rustc_lexer`; with `in-rust-tree`, the source enables `rustc_private` and imports `rustc_lexer` directly.

## Dependencies
Dependencies are workspace `arrayvec`, `text-size`, `rustc-hash`, `indexmap`, `stdx`, `intern`, and `ra-ap-rustc_lexer`, plus the local `span` crate with default features disabled.

## Integration Points
The crate is consumed by macro expansion, declarative macro parsing, proc-macro bridges, and parsing code that needs a compiler-like token stream abstraction. The `span` dependency ties token trees to rust-analyzer's source and hygiene model.

## Risks
Feature-gated rustc integration must stay compatible with compiler-internal crates. Since token-tree storage is performance-sensitive, dependency upgrades that change allocation or symbol behavior can affect memory footprint. Disabling doctests means API examples are not checked here.

## Test/Build Signals
Primary build signal is `cargo check -p tt` with default features and, when relevant, with `--features in-rust-tree`. Meaningful tests should exercise literal parsing, span compression, tree iteration, builder balancing, and token transformation.

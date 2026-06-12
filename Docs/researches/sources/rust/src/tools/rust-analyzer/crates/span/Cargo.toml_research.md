# Research: sources/rust/src/tools/rust-analyzer/crates/span/Cargo.toml

## Purpose
This manifest defines the `span` crate, which owns file/span identity types for rust-analyzer. It packages AST IDs, hygiene contexts, span maps, and edition-aware file IDs.

## Important APIs and Data Structures
The crate exposes the library in `src/lib.rs`. Key dependencies enable `AstIdMap`, `SyntaxContext`, `SpanMap`, and `RealSpanMap`. Features are `default = ["salsa"]` and `in-rust-tree`.

## Control Flow
Cargo resolves workspace metadata, local dependencies on `vfs`, `syntax`, and `stdx`, and optional `salsa`. With default features, hygiene contexts use salsa interning; without it, fallback raw IDs are compiled.

## Dependencies
External dependencies include `la-arena`, optional `salsa`, `rustc-hash`, `hashbrown`, and `text-size`. Local dependencies are `vfs`, `syntax`, and `stdx`; dev-dependency repeats `syntax`.

## Integration Points
Other rust-analyzer crates depend on `span` for source ranges, macro expansion mapping, and stable AST identity. The `in-rust-tree` feature allows compiling inside the Rust source tree with `rustc_private`.

## Risks
Changing features or dependency versions can affect salsa ID encoding, hash table behavior, or span memory layout. The crate is foundational, so manifest changes have broad rebuild and compatibility impact.

## Test/Build Signals
`cargo test -p span` validates unit tests in `ast_id.rs` and compile-time assertions in `lib.rs` and `ast_id.rs`. Feature combinations `--no-default-features` and `--features in-rust-tree` are important build signals.

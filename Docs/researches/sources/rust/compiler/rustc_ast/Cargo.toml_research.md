# Research: sources/rust/compiler/rustc_ast/Cargo.toml

## Purpose

This manifest defines the `rustc_ast` crate. The crate is the compiler component for abstract syntax tree data structures and related parsing-facing utilities, and this file declares the package metadata plus the crates it needs to build.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_ast"`, `version = "0.0.0"`, and `edition = "2024"`.
- External dependencies: `bitflags`, `memchr`, `rustc-literal-escaper`, `smallvec`, `thin-vec`, and `tracing`.
- Internal path dependencies: `rustc_ast_ir`, `rustc_data_structures`, `rustc_index`, `rustc_macros`, `rustc_serialize`, and `rustc_span`.
- `smallvec` is configured with `union` and `may_dangle` features, matching compiler-oriented compact collection and drop-check needs.

## Control Flow

As a Cargo manifest, this file has no runtime control flow. Cargo reads it to resolve and compile `rustc_ast` and its dependencies. The alphabetical tidy comments indicate dependency ordering is maintained by project tooling or convention.

## Dependencies

The dependency list shows `rustc_ast` sits near the front end of the compiler stack. It depends on span/source-location handling, serialization, index types, AST IR, macros, common data structures, literal escaping, byte searching, compact vectors, flags, and tracing instrumentation. These dependencies are declared here but their APIs are not implemented in this file.

## Integration Points

Other compiler crates can depend on `rustc_ast` as the AST representation crate. The path dependencies integrate it with adjacent rustc workspace crates under `compiler/`. External crates such as `thin-vec` and `smallvec` support memory-conscious AST collections, while `rustc_span` and `rustc_serialize` connect AST nodes to source locations and encode/decode flows.

## Risks

The manifest does not itself reveal which features of each dependency are used by source files. Dependency version or feature changes can affect AST memory layout, serialization behavior, macro derives, tracing, or literal parsing. Because this file only declares dependencies, source-level API risks must be assessed in the crate's Rust files, not from this manifest alone.

## Test and Build Signals

Successful `cargo check` or `cargo test` for `rustc_ast` indicates that these dependency declarations are sufficient for the crate sources. There are no tests in this manifest. The tidy alphabetical markers are a static maintenance signal: dependency additions should preserve the ordered block.

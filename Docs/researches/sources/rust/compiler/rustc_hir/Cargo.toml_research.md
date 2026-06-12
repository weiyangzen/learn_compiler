# Research: sources/rust/compiler/rustc_hir/Cargo.toml

## Purpose
This manifest defines the `rustc_hir` crate, which contains rustc's high-level intermediate representation types, attributes, visitors, stability metadata, lang items, and related compiler-facing data structures.

## Important APIs and Data Structures
The manifest sets `name = "rustc_hir"`, version `0.0.0`, edition `2024`, and declares dependencies on local rustc crates such as `rustc_abi`, `rustc_arena`, `rustc_ast`, `rustc_data_structures`, `rustc_errors`, `rustc_hashes`, `rustc_hir_id`, `rustc_index`, `rustc_lint_defs`, `rustc_macros`, `rustc_serialize`, `rustc_span`, and `rustc_target`. External dependencies include `bitflags`, `odht` with `nightly`, `smallvec` with `union` and `may_dangle`, `thin-vec`, and `tracing`.

## Control Flow
There is no runtime control flow in the manifest. Cargo uses it to compile the HIR crate and make its representation, allocation, serialization, diagnostics, and utility dependencies available.

## Dependencies
The local dependencies reflect HIR's central role between parsed AST and later compiler analyses. `rustc_arena` supports arena allocation, `rustc_hashes` supports stable hash fields, `rustc_span` supplies source locations and symbols, and `rustc_serialize` supports metadata encoding. External collection and tracing crates support compact data layout and diagnostics.

## Integration Points
Nearly every later compiler stage can depend on `rustc_hir`, so this manifest is a major bootstrap and layering boundary. The listed dependencies must stay synchronized with modules such as `arena.rs`, `hir.rs`, visitors, attributes, and stability support.

## Risks
Adding dependencies here has wide compile-time and layering impact. Version or feature changes to compact collection crates can affect HIR memory layout, performance, or nightly-only behavior.

## Test/Build Signals
Full rustc bootstrap is the primary signal. Crate-level unit tests and downstream compiler test suites catch dependency, serialization, visitor, and HIR API breakage.

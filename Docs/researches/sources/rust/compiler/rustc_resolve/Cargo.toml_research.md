# Research: sources/rust/compiler/rustc_resolve/Cargo.toml

## Purpose

`Cargo.toml` declares the `rustc_resolve` compiler crate. It defines the crate package metadata and the internal/external dependencies needed for name resolution, macro resolution, diagnostics, metadata access, HIR/AST integration, and supporting data structures.

## Important APIs and Data Structures

- Package metadata: `name = "rustc_resolve"`, `version = "0.0.0"`, and `edition = "2024"`.
- External crates include `indexmap`, `itertools`, `pulldown-cmark`, `smallvec`, `thin-vec`, and `tracing`.
- Internal compiler dependencies include `rustc_ast`, `rustc_expand`, `rustc_hir`, `rustc_middle`, `rustc_metadata`, `rustc_session`, `rustc_span`, `rustc_errors`, and supporting crates such as `rustc_data_structures`, `rustc_index`, and `rustc_arena`.

## Control Flow

Cargo uses this manifest to compile `rustc_resolve` with the listed dependencies. The file itself has no runtime control flow, but its dependency set determines which compiler subsystems the resolver can call during crate construction and name-resolution passes.

## Dependencies

The manifest depends mostly on sibling compiler crates by relative path. `pulldown-cmark` is built with the `html` feature and without default features. `smallvec` enables `union` and `may_dangle`. The dependency block is bracketed by tidy alphabetical comments, which indicates ordering is checked by repository tooling.

## Integration Points

This manifest integrates `rustc_resolve` into the compiler workspace. Source files in this crate rely on the declared dependencies for AST visitors, macro expansion interfaces, metadata loading, lint buffering, diagnostics, spans, arenas, and tracing.

## Risks

Removing a dependency can break resolver modules that are not obvious from a local file. Feature changes for external crates can alter available APIs or build configuration. The tidy alphabetical region should remain sorted to satisfy compiler repository checks.

## Test and Build Signals

Signals include `cargo check` or compiler bootstrap successfully resolving this crate, tidy passing dependency-order checks, and downstream resolver tests linking against the expected internal compiler crates.

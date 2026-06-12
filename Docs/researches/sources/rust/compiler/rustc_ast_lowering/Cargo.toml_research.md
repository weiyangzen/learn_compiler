# Research: sources/rust/compiler/rustc_ast_lowering/Cargo.toml

## Purpose
This manifest defines the `rustc_ast_lowering` crate, which lowers AST into HIR. It disables doctests for the library and declares the rustc-internal dependencies needed for parsing/lowering context, diagnostics, attributes, HIR construction, target info, and tracing.

## Important APIs/Data Structures
- Package metadata: `name = "rustc_ast_lowering"`, `version = "0.0.0"`, `edition = "2024"`.
- `[lib] doctest = false` avoids running doctests for compiler-internal lowering code.
- Dependencies include `rustc_ast`, `rustc_hir`, `rustc_middle`, `rustc_session`, `rustc_span`, `rustc_target`, and helper crates such as `smallvec`, `thin-vec`, and `tracing`.

## Control Flow
Cargo builds this crate as part of the rustc compiler dependency graph. The manifest itself has no runtime flow, but its dependency list controls which compiler services the lowering modules can access.

## Dependencies
All rustc dependencies are sibling path crates. Third-party dependencies are `smallvec` with `union` and `may_dangle` features, `thin-vec`, and `tracing`.

## Integration Points
The lowering source files in this work item rely on these dependencies for AST/HIR types, target inline-assembly validation, diagnostics, feature gates, arena allocation, and compiler session state.

## Risks
Adding dependencies here increases the compiler crate graph and can create layering issues. Removing or feature-changing `smallvec`/`thin-vec` can affect APIs used in lowering and AST data structures. Doctests are disabled intentionally because compiler-internal examples are not standalone public API.

## Test/Build Signals
Cargo/tidy checks validate dependency ordering and manifest consistency. A full rustc build is the primary signal that lowering dependencies remain valid.

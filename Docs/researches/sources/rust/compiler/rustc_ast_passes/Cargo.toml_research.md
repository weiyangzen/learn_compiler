# Research: sources/rust/compiler/rustc_ast_passes/Cargo.toml

## Purpose

This manifest defines the `rustc_ast_passes` compiler crate. The crate owns AST-level validation and feature-gating passes that run after parsing and before AST lowering. The manifest is small but important because it records the compiler-internal crates needed for diagnostics, language feature state, AST traversal, target ABI rules, and pretty-printing suggestions.

## Important APIs/Data Structures

The manifest does not define Rust APIs directly. Its important data is package metadata and dependency declarations:

- Package name: `rustc_ast_passes`.
- Version: `0.0.0`, matching internal rustc crate conventions.
- Edition: `2024`.
- External crates: `itertools` and `thin-vec`.
- Internal dependencies: `rustc_abi`, `rustc_ast`, `rustc_ast_pretty`, `rustc_attr_parsing`, `rustc_data_structures`, `rustc_errors`, `rustc_feature`, `rustc_hir`, `rustc_macros`, `rustc_session`, `rustc_span`, and `rustc_target`.
- `tidy-alphabetical-start` and `tidy-alphabetical-end` comments mark dependency order constraints for rustc tidy checks.

## Control Flow

Cargo reads this file before building the crate. The dependency graph enables `src/lib.rs`, which exposes `ast_validation` and `feature_gate` and keeps `errors` private. There is no runtime control flow in the manifest, but changes here directly affect which crates the AST passes can use.

## Dependencies

The dependency list matches the implementation responsibilities:

- `rustc_ast` and `rustc_ast_pretty` support AST traversal and suggestion rendering.
- `rustc_attr_parsing` supports built-in attribute validation and parsing.
- `rustc_errors`, `rustc_macros`, `rustc_session`, and `rustc_span` support structured diagnostics.
- `rustc_feature` supplies feature metadata and enabled-feature state.
- `rustc_hir` is used where attributes or lint paths interact with HIR-level definitions.
- `rustc_abi` and `rustc_target` support ABI and target-specific validation.
- `itertools`, `thin-vec`, and `rustc_data_structures` provide utility collections and iterator helpers used by validation code.

## Integration Points

The manifest makes `rustc_ast_passes` available as an internal compiler crate to later frontend phases. Its dependency on `rustc_ast_pretty` is especially relevant for diagnostics in `ast_validation.rs` that build machine-applicable or maybe-incorrect suggestions from AST fragments. The dependency on `rustc_macros` allows diagnostics in `errors.rs` to use derive macros.

## Risks

Because this is a compiler crate manifest, dependency churn can trigger tidy failures or unwanted coupling between compiler layers. Removing a dependency may break only a narrow diagnostic path, while adding one may violate layering expectations. The alphabetical tidy markers mean dependency edits must preserve sorted order inside the marked block.

## Test/Build Signals

Signals are build-system oriented: `cargo check` or the rustc bootstrap equivalent for `rustc_ast_passes` should resolve all internal paths, and rustc tidy should accept the alphabetical dependency block. Since there are no tests declared in this manifest, behavioral validation comes from compiling and running the crate's consumers and AST-pass UI tests.

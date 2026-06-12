# Research: sources/rust/compiler/rustc_ast_passes/src/lib.rs

## Purpose

This crate root documents and exposes the AST passes that validate parsed Rust AST before lowering. It enables required unstable compiler-internal language features and declares the public module surface for validation and feature gating.

## Important APIs/Data Structures

- Public modules: `ast_validation` and `feature_gate`.
- Private module: `errors`.
- Crate-level feature gates: `deref_patterns`, `iter_intersperse`, and `iter_is_partitioned`.
- The module-level documentation states that the crate validates syntax parsed by `rustc_parse` before `rustc_ast_lowering`.

## Control Flow

There is no runtime control flow in this file. Compilation starts here, enables crate features, and makes the two pass modules available to downstream compiler code. The private `errors` module remains available to sibling modules via `crate::errors` without becoming part of the public crate API.

## Dependencies

Dependencies are declared in the crate manifest rather than here. This root file depends on the Rust compiler accepting the listed unstable features in an internal compiler crate and on the module files existing at `src/ast_validation.rs`, `src/errors.rs`, and `src/feature_gate.rs`.

## Integration Points

Other compiler crates import `rustc_ast_passes::ast_validation` and `rustc_ast_passes::feature_gate` through this module surface. The private `errors` module keeps diagnostic definitions coupled to this crate's passes rather than exporting them as general-purpose APIs.

## Risks

Changing module visibility affects downstream compiler phases. Making `errors` public would unnecessarily widen the API, while making either pass private would break callers. Removing crate-level feature attributes can break compilation if the implementation still uses those unstable language features.

## Test/Build Signals

The main signal is successful compilation of `rustc_ast_passes` and its dependents. Module visibility changes should be caught by compile errors in callers. Tidy and bootstrap checks also verify that the crate-level feature list and module graph remain acceptable for the compiler workspace.

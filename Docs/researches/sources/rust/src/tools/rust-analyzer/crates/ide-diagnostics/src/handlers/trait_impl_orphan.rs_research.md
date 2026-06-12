# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/trait_impl_orphan.rs

## Purpose
This handler reports orphan-rule violations where a crate tries to implement a foreign trait for a foreign type without a permitted local type.

## Important APIs/data structures
It consumes `hir::TraitImplOrphan`, wraps `d.impl_` in `InFile`, and emits `DiagnosticCode::RustcHardError("E0117")`.

## Control flow
The function directly creates a diagnostic over the full impl item with the standard orphan-rule message. It does not attach fixes.

## Dependencies
The handler depends only on HIR orphan-check diagnostics and crate diagnostic types. All coherence logic is upstream.

## Integration points
The emitted error matches rustc `E0117` and participates in normal IDE diagnostics.

## Risks
There is no local validation or repair path. Orphan rules involving generics, fundamental types, and local type coverage are subtle, so correctness rests on HIR.

## Test/build signals
Tests cover simple foreign trait/type impls, generic coverage, fundamental types like references/boxes, and allowed local-trait or local-type cases.

# Research: sources/rust/compiler/rustc_middle/src/mir/query.rs

## Purpose

`query.rs` defines compact data structures returned by MIR-related compiler queries. It covers coroutine layout metadata, const qualification results, region constraint diagnostic categories, and destructured constant output used by user-facing constant formatting.

## Important APIs and Data Structures

- `CoroutineSavedLocal` is the index type for locals saved into coroutine state.
- `CoroutineSavedTy<'tcx>` stores a saved local type, its original `SourceInfo`, and whether it should be ignored for trait-bound computations.
- `CoroutineLayout<'tcx>` records saved field types/names, fields present in each coroutine variant, variant source info, and a `BitMatrix` of storage conflicts.
- `ConstQualifs` records const qualification flags: interior mutability, drop requirements, non-const drop requirements, and error tainting.
- `ConstraintCategory<'tcx>`, `ReturnConstraint`, and `AnnotationSource` classify outlives constraints for diagnostics.
- `DestructuredConstant<'tcx>` returns an optional variant and field `(ConstValue, Ty)` pairs for aggregate constants.

## Control Flow

This file is mostly declarative. The custom `Debug` implementation for `CoroutineLayout` formats field types by saved-local index and variant fields by human-readable coroutine variant names from `ty::CoroutineArgs::variant_name`, while forcing regular formatting for variant field lists. Query producers fill these structures elsewhere; MIR consumers inspect them for diagnostics, layout decisions, or pretty output.

## Dependencies

The file depends on ABI indices (`FieldIdx`, `VariantIdx`), `ErrorGuaranteed`, `IndexVec`, `BitMatrix`, spans, symbols, MIR `ConstValue` and `SourceInfo`, and `crate::ty` types including `Ty`, coroutine argument helpers, and region variables. Derives integrate with rustc's stable hashing, encoding, folding, and visiting machinery.

## Integration Points

`mir::mod.rs` re-exports everything from this module. `CoroutineInfo` stores an optional `CoroutineLayout`. `pretty.rs` prints coroutine layouts when dumping MIR. Const-checking queries consume `ConstQualifs`, borrow-check diagnostics use `ConstraintCategory`, and constant pretty-printing consumes `DestructuredConstant` via destructuring queries.

## Risks

These types are query outputs, so field changes affect incremental hashing, metadata encoding, and downstream query consumers. `storage_conflicts` is ignored for type folding/visiting, which is intentional because it is layout metadata rather than type content. Constraint category ordering is diagnostic-significant; reordering variants can change reported error prioritization.

## Test and Build Signals

Signals include coroutine layout tests, borrow-check diagnostic tests that depend on constraint categories, const qualification tests, pretty-printing of coroutine layouts, and incremental compilation tests that exercise stable hashing and encoding of query results.

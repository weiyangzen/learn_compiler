# Research: sources/rust/compiler/rustc_hir_analysis/src/outlives/dump.rs

## Purpose

This small module emits diagnostics containing inferred outlives predicates for items annotated with the internal `#[rustc_dump_inferred_outlives]` attribute. It is a debugging and test-support path, not normal user-facing analysis.

## Important APIs and Data Structures

- `inferred_outlives(tcx)` is the only function.
- It reads `tcx.inferred_outlives_of(owner_id)` and formats `RegionOutlives` and `TypeOutlives` clauses as sorted strings.

## Control Flow

The function iterates over free HIR items, skips items without the dump attribute, queries inferred outlives predicates, converts each supported clause to a string, sorts the output, and emits a span error at the item definition with one note per predicate. Unexpected clause kinds are compiler bugs.

## Dependencies

It depends on HIR attribute lookup via `find_attr!`, outlives query results from `tcx`, `rustc_middle::ty::ClauseKind`, diagnostics, and `sym::rustc_dump_inferred_outlives`.

## Integration Points

`lib.rs` calls this from `check_crate` when `rustc_attrs` is enabled. The emitted diagnostics are useful for compiler UI tests that assert inferred lifetime requirements.

## Risks

The code assumes only outlives clauses appear in the query result. If `inferred_outlives_of` changes shape, this dump path will bug. Because it emits errors intentionally, it must remain gated behind internal attributes.

## Test and Build Signals

Signals are UI tests with `#[rustc_dump_inferred_outlives]` and sorted diagnostic notes. Build signals include successful compilation with `rustc_attrs` and no unexpected clause-kind bug.

# Research: sources/rust/compiler/rustc_mir_transform/src/sroa.rs

## Purpose
`sroa.rs` implements Scalar Replacement of Aggregates, splitting eligible aggregate locals into separate field locals so later optimizations can operate on scalars.

## Important APIs/Data Structures
The pass type is `ScalarReplacementOfAggregates`. Key helpers are `escaping_locals`, `ReplacementMap<'tcx>`, `compute_flattening`, `replace_flattened_locals`, and `ReplacementVisitor<'tcx, 'll>`. It uses `MirPatch`, `DenseBitSet`, `GrowableBitSet`, `IndexVec`, `FieldIdx`, and value-analysis helpers `excluded_locals` and `iter_fields`.

## Control Flow
`run_pass` skips coroutine bodies to avoid layout query cycles, initializes excluded locals, then loops until no new dead aggregate locals are produced. It computes escaping/ineligible locals, creates field locals for eligible aggregates, visits the body to rewrite places and expand aggregate operations, applies the patch, and adds newly dead aggregate locals to the excluded set for the next iteration. `ReplacementVisitor` expands storage markers, aggregate assignments, constant aggregate field extraction, copy/move aggregate assignments, debug info fragments, source scopes, and user type annotations.

## Dependencies
The file depends on MIR visitors, type/layout field iteration, language item checks, `LangItem::DynMetadata`, SIMD/union/enum exclusion, and patch application.

## Integration Points
It is enabled at MIR opt level 2. It exposes field-level locals for later const propagation, copy propagation, dead-store elimination, and codegen simplification.

## Risks
Eligibility is conservative: locals that escape, have address-observable layout, are unions/enums/SIMD/dyn metadata, or are used outside field projections are excluded. Replacement asserts no references to dead aggregate locals remain. Debug info expansion must preserve user-visible variable fragments.

## Test/Build Signals
Signals include MIR diffs showing aggregate field locals, validation after patching, debuginfo fragment tests, SIMD/dyn metadata exclusions, and coroutine cycle regression tests.

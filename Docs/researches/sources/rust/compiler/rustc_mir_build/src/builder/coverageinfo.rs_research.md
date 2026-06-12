# Research: sources/rust/compiler/rustc_mir_build/src/builder/coverageinfo.rs

## Purpose
This file collects and injects coverage instrumentation metadata during MIR construction. It handles condition and branch coverage markers before later coverage passes turn them into counters.

## Important APIs/data structures
`CoverageInfoBuilder` stores `nots`, a `BlockMarkerGen`, and optional `BranchInfo`. `BranchInfo` accumulates `BranchSpan` records. `NotInfo` maps condition expressions nested under unary `!` to the enclosing not-expression and whether true/false arms are flipped. `BlockMarkerGen` creates monotonically increasing `BlockMarkerId`s and injects `CoverageKind::BlockMarker` statements.

## Control flow
`new_if_enabled` returns `None` unless coverage is enabled and the function is eligible. `visit_unary_not` pre-walks unary-not expressions only when branch coverage is enabled, filling `nots` through `visit_with_not_info`. `register_two_way_branch` injects true/false block markers and records their span.

`Builder::visit_coverage_standalone_condition` handles non-lazy boolean conditions by splitting the current block into a diamond, injecting true/false markers, and returning control through a join block. `visit_coverage_branch_condition` instruments existing then/else blocks, adjusting for unary-not lowering by using `NotInfo`. `visit_coverage_conditional_let` instruments let-else and if-let branch paths using the pattern span.

## Dependencies
The file depends on MIR coverage data structures, THIR expression and pattern nodes, `UnOp::Not`, `TyCtxt` coverage session flags, local definition eligibility queries, and CFG mutation helpers.

## Integration points
MIR builder calls these hooks while lowering expressions and pattern conditions. The resulting `CoverageInfoHi` is stored on the MIR body and consumed by later coverage instrumentation passes.

## Risks
Unary `!` lowering swaps branches, so incorrect `is_flipped` handling produces inverted coverage. Lazy logical operations are intentionally skipped as standalone conditions because their normal lowering already creates branches. Marker IDs and branch span records must remain consistent.

## Test/build signals
Relevant tests include coverage for `if`, `if !cond`, nested `!`, `&&`/`||`, standalone boolean conditions, let-else, if-let and let chains, plus coverage disabled or ineligible functions.

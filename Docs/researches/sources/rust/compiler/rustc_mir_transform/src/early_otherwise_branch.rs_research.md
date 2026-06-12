# Research: sources/rust/compiler/rustc_mir_transform/src/early_otherwise_branch.rs

## Purpose

`early_otherwise_branch.rs` optimizes nested `SwitchInt` patterns where multiple child switches share the same otherwise destination. It hoists or reuses a child discriminant comparison so the common otherwise branch can be reached earlier.

## Important APIs and Data Structures

- `EarlyOtherwiseBranch` implements `crate::MirPass`.
- `OptimizationData` records the destination, child place/type/source info, and whether a discriminant must be hoisted.
- `evaluate_candidate(tcx, body, parent)` recognizes eligible parent/child switch shapes.
- `verify_candidate_branch()` validates each child branch against the expected value and destination.

## Control Flow

At MIR opt level 2, the pass scans all basic blocks, evaluates parent `SwitchInt` candidates, and for each success creates a patch. If needed, it inserts a temp assignment for `discriminant(child_place)`. It then creates a boolean temp for `parent_discriminant != child_discriminant`, builds a new equality switch block that preserves the child target mapping for matching values, patches the parent terminator to branch to the common destination on inequality or to the new equality switch on equality, applies the patch, and finally simplifies CFG if any transformation occurred.

## Dependencies

The file depends on MIR builders and terminators, `TyCtxt`, `Ty`, `MirPatch`, `simplify_cfg`, and tracing. It uses `BinOp::Ne`, `Rvalue::Discriminant`, `SwitchTargets`, and `TerminatorKind::if_`.

## Integration Points

The pass runs as a MIR optimization and creates new basic blocks/statements that later simplification cleans up. It targets match lowering patterns over enum discriminants or integer-like discriminants, improving branch structure before later optimizations/codegen.

## Risks

Hoisting a discriminant can be UB if the value is invalid on paths where the original code would not compute it. The pass therefore only hoists when the parent otherwise block is empty unreachable. Candidate validation is intentionally strict: child statements, switch operands, targets, types, and otherwise destinations must match exactly. Cleanup blocks are skipped. Incorrect target construction can change match semantics.

## Test and Build Signals

Tests should cover optimized nested matches, no-op cases with cleanup blocks, mismatched child types, extra child statements, non-unreachable otherwise paths, invalid branch shapes, and CFG cleanup after new blocks. MIR dumps should show the inserted discriminant temp, inequality temp, parent `if`, and equality `SwitchInt`.

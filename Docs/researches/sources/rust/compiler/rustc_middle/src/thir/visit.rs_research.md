# Research: sources/rust/compiler/rustc_middle/src/thir/visit.rs

## Purpose

`thir/visit.rs` provides the default visitor and walker implementation for THIR. It lets analyses traverse THIR bodies consistently while making new fields visible at compile time through exhaustive deconstruction.

## Important APIs/Data Structures

The primary API is `Visitor<'thir, 'tcx>`, which requires `thir()` and offers overridable `visit_expr`, `visit_stmt`, `visit_block`, `visit_arm`, and `visit_pat` hooks. Public walker functions are `walk_expr`, `walk_stmt`, `walk_block`, `walk_arm`, and `walk_pat`. The crate-visible `for_each_immediate_subpat` is shared with `Pat` methods in `thir.rs`.

## Control Flow

Default visit methods delegate to walkers. `walk_expr` matches every `ExprKind` and visits child `ExprId`, `BlockId`, `ArmId`, and pattern fields through indexed lookup in `Thir`. It skips leaf-like nodes such as locals, constants, literals, closure bodies, static refs, thread-local refs, and currently `Reborrow`, while still visiting operands and label blocks in inline asm. Statement, block, and arm walkers visit initializers, patterns, guards, bodies, and tail expressions in source-like order. Pattern walking treats guard patterns specially to visit both the subpattern and guard expression, then otherwise recurses through immediate subpatterns.

## Dependencies

The walkers depend on the THIR node definitions from the parent module and on `LoopMatchMatchData` for the combined `LoopMatch`/`Match` arm traversal. They rely on `Thir` indexing by node IDs rather than storing child references directly.

## Integration Points

Any THIR analysis can implement `Visitor` and override only the nodes it cares about. The module also supports pattern utilities in `thir.rs`; `Pat::walk` uses `for_each_immediate_subpat`, so visitor behavior and pattern helper behavior share the same immediate-subpattern definition.

## Risks

Traversal omissions are the main risk. The file intentionally destructures nodes so added fields force compile errors, but variant-level decisions still need semantic review, especially for closure bodies, inline asm symbolic function operands, and `Reborrow`, which are not recursively visited as ordinary expression children. Analyses that need constants must manually handle `ty::Const` and `mir::Const`, as the visitor deliberately has no constant hooks.

## Test/Build Signals

Build signals are compile errors when THIR shapes change without walker updates. Test signals should include targeted visitor-based tests or downstream analyses that confirm traversal of conditionals, blocks, matches, loop-match, inline asm labels/operands, let statements, guards, ADT bases, slices/arrays, or-patterns, and deref patterns.

# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseSpaceCollapse.cpp

## Purpose

This file implements the experimental sparse-space collapse pass. It finds consecutive, perfectly nested sparse iteration spaces over the same tensor and rewrites them into one wider `ExtractIterSpaceOp` plus one cloned `IterateOp`.

## Important APIs/data structures

- `CollapseSpaceInfo` pairs an `ExtractIterSpaceOp` with the single `IterateOp` using it.
- `isCollapsableLoops` validates perfect nesting by comparing parent yielded values with child loop results and parent region iter args with child init args.
- `legalToCollapse` grows a candidate group when the next extracted space is consecutive, same-tensor, one-use, and nested through the previous iterator.
- `collapseSparseSpace` builds the replacement collapsed space, clones the innermost loop, remaps init args, and rewires coordinate block arguments.
- `SparseSpaceCollapsePass` walks a `func::FuncOp`, collects collapse groups, then mutates IR after the walk.
- `createSparseSpaceCollapsePass` exposes the pass constructor.

## Control Flow

The pass walks `ExtractIterSpaceOp` operations in a function. It accumulates a current group when each space can legally extend the previous one. If a space cannot extend the current group, the pass stores the current group and tries to start a new group with the current op. After the walk, every collected group is sent to `collapseSparseSpace`.

`collapseSparseSpace` ignores single-space groups. For larger groups, it creates one `ExtractIterSpaceOp` from the root low level to the leaf high level. It clones the innermost loop at the root scope, maps the leaf space to the collapsed space, maps innermost init args to root init args, inserts coordinate arguments for outer loops, composes `crdUsedLvls` with level shifts, updates the iterator type, replaces root loop results, and erases the old root loop and root space.

## Dependencies

- Sparse tensor IR ops: `ExtractIterSpaceOp`, `IterateOp`, iterator types, coordinate-used bitsets.
- MLIR loop interfaces for generic loop result/init/yield inspection.
- `IRMapping` for cloning the innermost loop with remapped operands.
- Function pass infrastructure from sparse tensor `Passes.h.inc`.

## Integration Points

This pass runs on function IR containing sparse iteration ops, likely after sparsification has produced nested sparse-space extraction and before final sparse iteration lowering. It changes the shape of sparse iteration spaces consumed by later lowering passes such as sparse iteration to SCF.

## Risks

- The implementation is intentionally naive and notes that it does not handle complex cases with multiple spaces extracted in the same block.
- It assumes root and leaf extracted spaces have one use.
- Collapsing mutates block arguments and replaces coordinate uses; incorrect argument ordering or `crdUsedLvls` shifts would break downstream iteration semantics.
- Only simple consecutive iteration over one tensor is supported; coiteration and non-perfect nesting are rejected.

## Test/build signals

Useful tests should check consecutive nested sparse spaces collapse into a single wider space and preserve loop-carried values. Non-collapsible cases should remain unchanged: different tensors, intervening ops, multiple users, non-perfect nesting, and coiteration-like use patterns. Build coverage comes from the sparse tensor transform pass registration and MLIR sparse iteration lowering tests that consume collapsed IR.

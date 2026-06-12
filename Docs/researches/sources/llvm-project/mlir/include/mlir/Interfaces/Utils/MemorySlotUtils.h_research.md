# Research: sources/llvm-project/mlir/include/mlir/Interfaces/Utils/MemorySlotUtils.h

## Purpose
This header declares small helper routines shared by implementations of MLIR memory slot interfaces, especially promotion-oriented region operations. The utilities support updating region terminators and rebuilding operations with different result types.

## Important APIs/Data Structures
- `memoryslot::updateTerminator` appends the reaching definition for a block to its terminator, falling back to a default reaching definition when the block has no recorded value.
- `memoryslot::replaceWithNewResults` creates a shallow replacement operation with new result types, moves regions out of the original operation, and erases the original.
- The functions operate on `Block`, `Value`, `DenseMap<Block *, Value>`, `RewriterBase`, `Operation`, and `TypeRange`.

## Control Flow
Promotion code computes reaching definitions per block, then calls `updateTerminator` to wire the value through control-flow exits. When an operation's results need to change as part of promotion or slot elimination, `replaceWithNewResults` performs the structural rebuild while preserving nested regions by moving them.

## Dependencies
The header includes `mlir/IR/PatternMatch.h` for `RewriterBase` and core IR mutation APIs. It is namespaced under `mlir::memoryslot` and depends on definitions supplied elsewhere for memory slot interfaces.

## Integration Points
Implementations of `PromotableRegionOpInterface` and related memory slot transformations can use these helpers to avoid duplicating low-level IR mutation. Pattern rewrites that alter region op result types can use `replaceWithNewResults` to keep rewriter bookkeeping correct.

## Risks
`updateTerminator` assumes the terminator contract accepts the extra operand; using it on the wrong terminator shape can create invalid IR. Rebuilding an op with moved regions changes operation identity and can invalidate pointers or analyses. The default reaching definition path must be semantically valid for dead or slot-free blocks.

## Test/Build Signals
Promotion tests should check terminator operand updates for live, dead, and slot-unused blocks. Region-op rewrite tests should verify result type replacement, region preservation, and correct erasure of the original op. Build coverage comes from memory slot interface users including this utility header.

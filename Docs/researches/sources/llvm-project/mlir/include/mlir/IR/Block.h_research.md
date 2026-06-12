# Research: sources/llvm-project/mlir/include/mlir/IR/Block.h

## Purpose

`Block.h` declares MLIR's `Block`, an ordered list of operations with block arguments, parent region linkage, predecessor/successor graph access, walking utilities, and block manipulation helpers.

## Important APIs/Data Structures

- `Block` inherits from `IRObjectWithUseList<BlockOperand>` and `llvm::ilist_node_with_parent<Block, Region>`.
- Block argument APIs include `getArguments`, type iteration, add/insert/erase operations, indexed access, and predicate-based erasure.
- Operation list APIs expose `llvm::iplist<Operation>`, iterators, push/front/back, typed `getOps`, and `without_terminator`.
- CFG APIs include predecessor iterators, successor ranges, single/unique predecessor queries, successor indexing, and reachability.
- Structural APIs include insertion/movement between regions, erase, splitBlock, parent queries, block numbering, operation order validation/recompute, printing, and walking.

## Control Flow

Blocks live inside regions through intrusive lists. Moving or inserting a block updates its parent relationship through list traits. Clearing or destroying a block first drops references, then removes operations in reverse so uses are destroyed before definitions.

Walkers iterate operations with early-increment support so callbacks can erase operations under documented pre/postorder conditions. CFG traversal derives predecessors from block use-lists and successors from the terminator operation's block operands.

## Dependencies

The header depends on `BlockSupport.h`, generic MLIR visitors, LLVM `SmallPtrSet`, `BitVector`, raw streams, and the forward-declared operation, region, type, location, and value range infrastructure.

## Integration Points

Blocks are core IR containers used by regions, operations with regions, control-flow terminators, dominance/reachability analysis, IR mutation utilities, printing, and walkers. Operation list ownership connects to `BlockSupport.h` intrusive list traits.

## Risks

Argument insertion is expected only when the block has no predecessors, because branch operands would otherwise become inconsistent. `computeBlockNumber` is O(N) and intended for diagnostics rather than semantics. Operation order validity is tracked separately and must be invalidated/recomputed after mutations that affect ordering.

## Test/Build Signals

Signals include block argument mutation tests, operation insertion/removal and reverse destruction tests, terminator detection, predecessor/successor iteration, reachability with exclusions, split-block behavior, operation order verification, and walk erasure behavior in pre- and postorder.

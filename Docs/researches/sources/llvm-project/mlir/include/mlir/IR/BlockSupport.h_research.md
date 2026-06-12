# Research: sources/llvm-project/mlir/include/mlir/IR/BlockSupport.h

## Purpose

`BlockSupport.h` defines helper types that support MLIR blocks: block operands, predecessor/successor ranges, block ranges, typed operation iterators, and intrusive-list traits for operations and blocks.

## Important APIs/Data Structures

- `BlockOperand` is an `IROperand` specialization holding a `Block *`, typically for terminator successors.
- `PredecessorIterator` maps block use-list entries back to predecessor blocks and exposes successor indices.
- `SuccessorRange` is an indexed accessor range over a terminator's block operands.
- `BlockRange` abstracts over either `Block *` arrays or successor ranges.
- `detail::op_filter_iterator` and `detail::op_iterator` provide typed operation filtering and casting for block operation lists.
- LLVM `DenseMapInfo<SuccessorRange>` supports hashing successor ranges.
- `ilist_traits<Operation>` and `ilist_traits<Block>` customize add/remove/transfer behavior for intrusive operation and block lists.

## Control Flow

Terminator operations own `BlockOperand` entries pointing at successor blocks. Each target block's use-list therefore describes its predecessors; `PredecessorIterator` walks that use-list and unwraps each operand to the containing predecessor block. Successor iteration walks the operand array of the terminator.

Intrusive list traits update parent pointers and ownership bookkeeping whenever operations or blocks are inserted, removed, transferred, or deleted. Typed operation iterators filter the raw block operation list with `isa` and map surviving operations through `cast`.

## Dependencies

The file depends on MLIR `Value`/`IROperand` support, LLVM `PointerUnion`, `ilist`, `ilist_node`, indexed accessor ranges, DenseMap hashing, and forward-declared `Block`, `Operation`, and `Region` classes.

## Integration Points

This header is consumed by `Block.h` and indirectly by most IR mutation and CFG utilities. It ties terminator successor operands to predecessor queries and ties intrusive operation/block lists to parent block/region maintenance.

## Risks

Predecessor iteration depends on successor operands being correctly maintained by terminator operations. Duplicate predecessor edges remain distinct use-list entries, which affects single-predecessor semantics in `Block`. Intrusive-list trait bugs can corrupt parent pointers or ownership during transfer. `SuccessorRange` hashing is structural and must preserve special empty/tombstone handling.

## Test/Build Signals

Signals include CFG tests for successor/predecessor iteration, duplicate edge behavior, block range construction from arrays and successor ranges, typed operation iteration, DenseMap use of successor ranges, and list transfer/removal tests that validate parent block/region updates.

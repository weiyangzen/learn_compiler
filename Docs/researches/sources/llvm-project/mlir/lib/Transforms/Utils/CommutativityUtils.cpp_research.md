# Research: sources/llvm-project/mlir/lib/Transforms/Utils/CommutativityUtils.cpp

## Purpose

`CommutativityUtils.cpp` implements a rewrite pattern that deterministically orders operands of commutative operations. The goal is to simplify downstream pattern matching by normalizing equivalent commutative operand arrangements.

## Important APIs/Data Structures

- `AncestorType` classifies an operand ancestor as a block argument, non-constant op, or constant-like op.
- `AncestorKey` stores an ancestor class plus operation name and defines ordering.
- `CommutativeOperand` stores an operand, BFS queue of ancestors, visited ancestor set, and computed key prefix.
- `SortCommutativeOperands` is a `RewritePattern` matching any operation and rewriting only those with `OpTrait::IsCommutative`.
- `populateCommutativityUtilsPatterns()` registers the pattern.

## Control Flow

For each commutative op, the pattern wraps each operand in a `CommutativeOperand`, initializes its BFS with the defining op or null for block arguments, and computes an initial key. It stable-sorts the operands using a comparator that lazily advances BFS traversals until one key is ordered before the other. The comparator orders block arguments first, non-constant operations next by name, and constant-like operations last by name. If sorting changes operand order, `modifyOpInPlace()` updates the operation operands.

## Dependencies

The file depends on `mlir/Transforms/CommutativityUtils.h`, MLIR operation traits and rewrite APIs made available through that header, LLVM containers, and the C++ standard queue.

## Integration Points

Passes can call `populateCommutativityUtilsPatterns()` to include the normalization pattern in a `RewritePatternSet`. The pattern relies on operations marking themselves with `OpTrait::IsCommutative` and constant operations using `OpTrait::ConstantLike`.

## Risks

The comparison key intentionally ignores attributes, result types, and other semantic details, so it is a deterministic heuristic rather than a full semantic ordering. Very large operand dependency graphs can make lazy BFS comparison expensive. The visited set only tracks operation ancestors; repeated block-argument null entries can still appear in keys. Reordering assumes the op's commutative trait covers all operands in their current order.

## Test/Build Signals

Tests should check constants move after non-constant computed operands, block arguments order before operation-defined values, stable sorting of equal keys, no rewrite for non-commutative operations, and convergence when the pattern is applied repeatedly. Build signals include access to the commutativity utility header and rewrite infrastructure.

# Research: sources/llvm-project/mlir/lib/IR/PatternMatch.cpp

## Purpose
`PatternMatch.cpp` implements core pattern and rewriter support: pattern benefits and roots, rewrite-pattern vtable anchoring, listener-aware replacement/erasure/movement APIs, block/region inlining, use replacement, result erasure by operation reconstruction, and block splitting.

## Important APIs/data structures
- `PatternBenefit` encodes pattern priority and reserves an impossible-to-match sentinel.
- `Pattern` supports roots by operation name, any op, interface TypeID, or trait TypeID, and stores generated operation names as `OperationName` instances.
- `RewritePattern::anchor` provides an out-of-line vtable anchor.
- `RewriterBase` APIs include `replaceOp`, `replaceAllOpUsesWith`, `eraseOp`, `eraseBlock`, `eraseOpResults`, `finalizeOpModification`, `replaceUsesWithIf`, `inlineBlockBefore`, `mergeBlocks`, `splitBlock`, `inlineRegionBefore`, `moveBlockBefore`, and `moveOpBefore/After`.

## Control Flow
Pattern construction records the root discriminator and converts generated operation names into context-bound `OperationName`s. Rewriter replacement first notifies listeners, replaces result uses, then erases the old operation. Erasure has a fast path without listeners and a listener-aware recursive path that erases nested operations before enclosing operations, walking blocks in post-order so successor blocks and users are removed before predecessors and definitions. Graph regions are handled by explicitly dropping uses where SSA dominance assumptions may not apply.

Block inlining replaces source block arguments with provided values, moves operations directly or one by one depending on listener presence, adjusts insertion points when needed, and erases the emptied source block. `eraseOpResults` reconstructs the operation with a filtered result type list, moves regions into the replacement op, then replaces erased results with null values and kept results with new results. Movement APIs capture previous insertion positions and notify listeners after the move.

## Dependencies
The file depends on pattern-match APIs, IR iterators, `RegionKindInterface`, and LLVM `SmallPtrSet`. It uses MLIR operations, blocks, regions, values, insertion guards, operation states, and listener abstractions.

## Integration Points
Greedy canonicalization, conversion, dialect-specific rewrites, and transform utilities rely on `RewriterBase` for legal IR mutation with optional listeners. Region-kind queries integrate with erasure behavior for graph regions. Pattern roots and benefits feed pattern applicators and rewrite drivers.

## Risks
Listener-aware erasure is deliberately more complex than raw erase; notification order must reflect a consistent IR view. Replacing operations requires exact result-count matches unless using `eraseOpResults`. Block inlining asserts no predecessors/successors in cases that would make control flow invalid. Graph regions can have uses after ordinary dominance assumptions fail, so dropping uses is necessary but risky if callers expected use preservation. Insertion-point adjustment is subtle when erasing or moving the operation at the current insertion point.

## Test/build signals
Signals include rewrite-driver tests with and without listeners, nested op erasure order tests, graph-region erasure tests, block split/merge/inline tests, use-replacement tests with preserved users, and result-erasure tests for operations with regions. Debug builds should exercise assertions around result counts and control-flow preconditions.

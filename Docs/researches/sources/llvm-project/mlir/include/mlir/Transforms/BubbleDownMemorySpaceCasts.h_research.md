# Research: sources/llvm-project/mlir/include/mlir/Transforms/BubbleDownMemorySpaceCasts.h

## Purpose

`BubbleDownMemorySpaceCasts.h` declares pattern population for moving memory-space cast operations downward through compatible IR.

## Important APIs and Data Structures

- `populateBubbleDownMemorySpaceCastPatterns(RewritePatternSet &patterns, PatternBenefit benefit)` adds rewrite patterns to a set.
- `PatternBenefit` controls pattern priority.
- `RewritePatternSet` is the mutable pattern collection to populate.

## Control Flow

A pass creates a rewrite pattern set, calls this function with a desired benefit, freezes/applies the set, and the patterns rewrite eligible cast placements so casts are closer to their uses.

## Dependencies

The header forward-declares `PatternBenefit` and `RewritePatternSet` and otherwise has no includes.

## Integration Points

It is used by transformation passes that canonicalize or lower memory-space casts. The populated patterns are applied through greedy or dialect-conversion rewrite drivers.

## Risks

Incorrect bubbling can change memory-space semantics or dominance if casts are moved across incompatible operations. Pattern benefit must avoid fighting other canonicalization patterns.

## Test and Build Signals

Signals include transform pass builds, rewrite tests showing casts sink through supported operations, verifier-clean IR after rewrites, and negative tests where casts do not move across illegal boundaries.

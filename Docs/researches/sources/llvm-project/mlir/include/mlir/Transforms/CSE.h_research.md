# Research: sources/llvm-project/mlir/include/mlir/Transforms/CSE.h

## Purpose

`CSE.h` declares programmatic common subexpression elimination utilities for MLIR operations and regions.

## Important APIs and Data Structures

- `eliminateCommonSubExpressions(RewriterBase &, DominanceInfo &, Operation *, bool *changed, int64_t *numCSE, int64_t *numDCE)` deduplicates within an operation and reports optional statistics.
- `eliminateCommonSubExpressions(RewriterBase &, DominanceInfo &, Region &, bool *changed)` deduplicates within a region without statistics.
- The API depends on a caller-provided rewriter and dominance analysis.

## Control Flow

Callers compute or supply `DominanceInfo`, create a rewriter, and invoke the operation or region overload. The implementation finds equivalent dominating operations, replaces duplicates, erases dead operations, and updates optional change/stat counters.

## Dependencies

The header forward-declares `DominanceInfo`, `Operation`, `Region`, and `RewriterBase`, and includes standard integer types.

## Integration Points

The utilities can be used by the standalone CSE pass and by other rewrite drivers, including greedy rewrite configurations that run CSE between iterations.

## Risks

Correctness depends on valid dominance information and side-effect/equivalence rules in the implementation. Rewriter listeners may observe replacements/erasures. Region overload users cannot get detailed CSE/DCE counts.

## Test and Build Signals

Signals include CSE pass tests, dominance-sensitive deduplication tests, statistic reporting tests for operation overloads, listener behavior tests, and verifier-clean IR after replacement and dead-code deletion.

# Research: sources/llvm-project/polly/include/polly/ForwardOpTree.h

## Purpose

`ForwardOpTree.h` declares a Polly SCoP transformation that redirects scalar reads to array elements known to contain the same value. The goal is to reduce scalar accesses and increase scheduler freedom, also simplifying work for DeLICM.

## Important APIs and Data Structures

- `bool runForwardOpTree(Scop &S)` is the pass entry point and returns whether the SCoP changed.
- The pass works on `Scop` and, by implication, its `ScopStmt` and `MemoryAccess` model from `ScopInfo.h`.

## Control Flow

After SCoP construction, the pass scans scalar reads and determines whether an array element can provide the same value. It redirects eligible reads, reducing scalar memory modeling pressure. The header notes that even if all reads of a scalar definition are redirected, removing the original scalar write is not the current focus.

## Dependencies

The header only forward-declares `Scop`. Implementation necessarily depends on Polly memory-access modeling and likely on access equivalence/provenance analysis.

## Integration Points

`Pass/PhaseManager.h` includes an `Optree` phase. This pass feeds schedule optimization and DeLICM by lowering the number of scalar dependences that constrain transformations.

## Risks

The core risk is semantic equivalence: the replacement array element must contain the same value for every relevant statement instance and runtime context. Bad redirection can break SSA value semantics. The pass can also stale dependence information, so consumers must recompute or abandon dependences after changes.

## Test and Build Signals

Tests should inspect reduced scalar accesses and unchanged generated program behavior. A useful regression signal is that follow-on dependence analysis reports fewer scalar dependences without introducing invalid schedules.

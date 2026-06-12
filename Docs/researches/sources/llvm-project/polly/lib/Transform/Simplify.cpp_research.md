# Research: sources/llvm-project/polly/lib/Transform/Simplify.cpp

## Purpose

`Simplify.cpp` removes unnecessary statements, accesses, and instructions from a Polly SCoP. It simplifies memory access lists by removing empty-domain statements, empty writes, overwritten writes, coalescible writes of the same value, redundant writes, dead accesses, dead instructions, and side-effect-free statements.

## Important APIs and Data Structures

- `polly::runSimplify(Scop &S, int CallNo)`: exported simplification entry point.
- `polly::getAccessesInOrder(ScopStmt &Stmt)`: exported helper that orders implicit scalar reads, explicit array accesses, and implicit scalar writes.
- `SimplifyImpl`: local implementation class storing per-run counters and the current `Scop`.
- Core methods include `removeEmptyDomainStmts`, `removeEmptyPartialAccesses`, `removeOverwrites`, `coalesceWrites`, `removeRedundantWrites`, `markAndSweep`, and `removeUnnecessaryStmts`.
- `underapproximatedAddMap`: bounded-complexity union-map builder used to avoid ISL blowups when tracking overwritten elements.

## Control Flow

`runSimplify` constructs `SimplifyImpl`, runs it with the SCoP's `LoopInfo`, optionally prints the result, and returns whether anything changed. `SimplifyImpl::run` executes a fixed simplification sequence: remove statements whose effective domains are empty under the SCoP context, remove empty write accesses, remove earlier writes overwritten later in the same statement, coalesce compatible writes that store the same value, remove writes that write a value already known for that element, mark reachable virtual instructions and memory accesses, sweep unused ones, and finally call `Scop::simplifySCoP(true)` to remove statements without side effects.

The access simplifiers rely on statement-local ordering. Region statements are treated more conservatively because explicit accesses inside non-affine subregions do not have a reliable total order. The mark-and-sweep phase delegates reachability to `markReachable` and then rewrites each statement's memory access and instruction lists.

## Dependencies

This file depends on `ScopInfo`, `Options`, `GICHelper`, `ISLOStream`, `ISLTools`, `VirtualInstruction`, LLVM statistics/debug support, and ISL sets/maps. It is also used by `MatmulOptimizer.cpp` through `getAccessesInOrder`.

## Integration Points

`runSimplify` is the transform pipeline hook. Its mutations are applied directly to `ScopStmt` objects through `removeSingleMemoryAccess`, `setNewAccessRelation`, `setInstructions`, `removeStmts`, and `simplifySCoP`.

`getAccessesInOrder` is an important cross-file contract: matrix multiplication and tensor-contraction recognition use it to reason about the order of reads and writes in a statement.

## Risks

Correctness depends on conservative ordering rules. Region statements are only partly ordered, so explicit accesses may stop simplification. ISL complexity is capped in overwrite tracking; underapproximation preserves safety but may miss removable writes. Coalescing and redundancy removal compare LLVM `Value *` identity and access relations, so semantically equal but syntactically different values are not simplified.

The pass removes instructions from SCoP statement instruction lists rather than from LLVM IR directly; downstream consumers must interpret the simplified SCoP model consistently. Dependence analyses computed before simplification may become stale if callers reuse them.

## Test and Build Signals

Tests should check each simplification category with `-polly-print-simplify`: empty domains, empty partial writes, overwritten writes, coalesced writes, redundant writes, dead scalar accesses, dead instructions, and statement removal. Statistics are split by `CallNo` for first and second simplification runs, so tests or diagnostics can distinguish pipeline positions. Build coverage requires the virtual instruction reachability helpers and ISL map/set operations.

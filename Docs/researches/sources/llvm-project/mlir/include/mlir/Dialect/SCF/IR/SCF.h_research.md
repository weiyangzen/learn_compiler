# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/IR/SCF.h

## Purpose
Primary public C++ header for the SCF dialect operations and helper APIs.

## Important APIs/Data Structures
Includes generated `SCFOpsDialect.h.inc` and `SCFOps.h.inc`. Exposes `buildTerminatedBody`, induction-variable owner queries, mutually-exclusive-branch checks, `promote` for `ForallOp`, `LoopNest`, `buildLoopNest` overloads, `replaceAndCastForOpIterArg`, and `computeUbMinusLb`.

## Control Flow
The helper APIs construct loop nests, identify owning loop ops from block arguments, promote forall bodies, and compute static trip-count-related differences. Generated operation classes implement the main SCF control-flow behavior.

## Dependencies
Depends on arith utilities, device mapping interfaces, MLIR builders/types, region kind, control flow, destination style, infer type, loop-like, memory slot, parallel combining, side-effect, and view-like interfaces.

## Integration Points
Included by SCF transforms, utilities, conversion passes, dialect users, and generated op implementations.

## Risks
Because this is a broad umbrella header, dependency expansion can affect compile times and layering. Helper functions must stay consistent with TableGen operation invariants for `scf.for`, `scf.parallel`, and `scf.forall`.

## Test/Build Signals
C++ compilation of SCF clients validates generated includes. Tests should cover loop nest builders, induction owner queries, static bound difference computation, and transformations using `promote` or iter-arg replacement.

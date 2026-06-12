# Research: sources/llvm-project/polly/include/polly/Simplify.h

## Purpose

`Simplify.h` declares SCoP simplification utilities. The pass removes or rewrites redundant SCoP structures and provides an ordering helper for memory accesses.

## Important APIs and Data Structures

- `llvm::SmallVector<MemoryAccess *, 32> getAccessesInOrder(ScopStmt &Stmt)` returns a deterministic access order for a statement.
- `bool runSimplify(Scop &S, int CallNo)` runs the simplification pass and returns whether it changed the SCoP.
- It forward-declares `MemoryAccess`, `Scop`, and `ScopStmt`.

## Control Flow

The phase manager has early and later simplify phases (`Simplify0`, `Simplify1`). Each invocation can use `CallNo` to distinguish phase-specific behavior or diagnostics. The pass inspects statements and accesses, orders accesses where needed, removes dead or redundant model pieces, and reports whether the SCoP changed.

## Dependencies

The direct dependency is `llvm/ADT/SmallVector.h`; all Polly model types are forward-declared.

## Integration Points

Simplification runs between JSON import, op-tree forwarding, DeLICM, DCE, and optimization phases. `ScopInfo::simplifySCoP` provides related model-level functionality.

## Risks

Removing a statement or access can invalidate lookup maps, dependences, and schedules. Access ordering must preserve semantic order for cases where memory effects are order-sensitive. Multiple simplify calls must avoid assuming state from a previous call that later passes may have changed.

## Test and Build Signals

Tests should cover empty statements, redundant scalar accesses, deterministic access order, and repeated simplify invocations. Build failures are likely if `MemoryAccess`/`ScopStmt` APIs change in `ScopInfo.h`.

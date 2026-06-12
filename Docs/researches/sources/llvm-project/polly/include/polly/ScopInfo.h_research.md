# Research: sources/llvm-project/polly/include/polly/ScopInfo.h

## Purpose

`ScopInfo.h` declares Polly's core polyhedral IR: memory objects, memory accesses, statements, SCoPs, and a cache that maps detected regions to SCoPs. It is the shared model consumed by most Polly analyses and transformations.

## Important APIs and Data Structures

- `MemoryKind` distinguishes real arrays from modeled scalar value storage, PHI storage, and exit-PHI storage.
- `ScopArrayInfo` describes an array/scalar object, including base pointer, element type, dimensions, ISL id, heap flag, and compatibility/read-only queries.
- `MemoryAccess` models reads, must-writes, may-writes, reduction-like accesses, access relations, invalid domains, scalar/PHI incoming values, new imported access relations, stride queries, and dimensionality updates.
- `InvariantAccess`, `InvariantEquivClassTy`, and related containers model invariant-load hoisting and equivalence classes.
- `ScopStmt` represents block, region, or copy statements with iteration domains, invalid domains, access lists, instruction mappings, scalar value maps, PHI maps, schedules, loop nesting, and mutation helpers.
- `Scop` owns statements, accesses, parameters, contexts, schedules, array info, alias groups, invariant accesses, SCEV affination, and lookup maps.
- `ScopInfo` caches `Scop` objects by `Region` and can invalidate/recompute them.

## Control Flow

`ScopInfo::getScop` asks detection whether a region is maximal and then uses `ScopBuilder` to construct the `Scop`. During construction, `Scop` creates array info, statements, access functions, domains, assumptions, alias groups, and schedules. Later passes query or mutate schedules, restrict domains, update access relations, simplify SCoPs, remove statements, and inspect reads/writes/dependences through union maps.

## Dependencies

The header includes `ScopDetection.h`, `SCEVAffinator.h`, `ScopHelper.h`, LLVM ADT/IR support, and ISL C++ wrappers. It relies on LLVM `Region`, `Loop`, `BasicBlock`, `Instruction`, `ScalarEvolution`, `DominatorTree`, `DataLayout`, `AssumptionCache`, and `OptimizationRemarkEmitter`.

## Integration Points

Almost every Polly phase integrates here: detection supplies contexts; builder fills the model; dependence analysis reads accesses/schedules; schedule optimizers rewrite schedules; JSON import/export reads and writes access/schedule state; code generation consumes statements, arrays, domains, schedules, and assumptions.

## Risks

This is the highest-impact interface in the subset. Risks include ISL context lifetime, raw pointer ownership of `MemoryAccess` objects through `unique_ptr`, stale maps after statement/access removal, mismatch between original and latest access relations, incorrect scalar/PHI modeling, invalid context handling, and schedule mutation without dependence revalidation. The class also encodes many assumptions about LLVM IR structure and SCEV translation.

## Test and Build Signals

Tests should cover SCoP creation, array info compatibility, scalar and PHI memory modeling, access relation import/update, domain restriction, schedule mutation, invariant loads, alias groups, SCEV-to-ISL conversion, statement removal, and printing. Build failures often come from LLVM IR/analysis API changes or ISL wrapper changes.

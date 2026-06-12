# Research: sources/llvm-project/mlir/include/mlir/Interfaces/SideEffectInterfaces.h

## Purpose
This header defines MLIR's C++ side-effect, resource, memory-effect, and speculation support types and utilities, then includes generated side-effect interface declarations. It is the main runtime API for asking whether operations read, write, allocate, free, are dead, or are speculatable.

## Important APIs/Data Structures
Core types are `SideEffects::Effect`, `SideEffects::Resource`, `DefaultResource`, `AutomaticAllocationScopeResource`, and `SideEffects::EffectInstance<EffectT>`. Speculation uses `Speculation::Speculatability`. Memory effects define `MemoryEffects::Effect`, `Allocate`, `Free`, `Read`, `Write`, and `MemoryEffects::EffectInstance`. Utility APIs include `hasUnknownEffects`, `hasSingleEffect`, `hasEffect`, `mightHaveEffect`, `isOpTriviallyDead`, `wouldOpBeTriviallyDead`, `isMemoryEffectFree`, `getEffectsRecursively`, `isSpeculatable`, and `isPure`.

## Control Flow
Operations expose generated memory effect interfaces or recursive memory effect traits. Utility functions query those effects, account for unknown effects conservatively, inspect recursive regions when requested, and decide whether operations are dead, memory-effect-free, speculatable, or pure. `EffectInstance` carries effect kind, resource, optional value/symbol/parameters, stage, and full-region flag.

## Dependencies
The header includes `mlir/IR/OpDefinition.h`, `llvm/ADT/Twine.h`, and generated `SideEffectInterfaces.h.inc`. It depends on MLIR `TypeID`, `PointerUnion`, values, operands, results, block arguments, symbols, and attributes.

## Integration Points
Canonicalization, dead-code elimination, LICM, speculation, hoisting/sinking, alias-aware transforms, and dialect op definitions use this header. The resource hierarchy gives a coarse abstract conflict model, while fine-grained aliasing remains outside this API.

## Risks
Unknown effects must be treated conservatively; assuming absence of an interface means purity is unsound. Non-addressable resources cannot have associated values, and the code can fatal-error if violated. Resource hierarchy is deliberately coarse, so using it as address/offset alias analysis is incorrect.

## Test/Build Signals
Tests should cover effect instance construction, resource parent/disjointness behavior, non-addressable value rejection, memory effect queries, recursive effect collection, dead-op checks, speculatability, and `Pure` equivalence. Build success requires generated interface declarations and implementations of utility functions.

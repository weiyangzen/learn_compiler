# Research: sources/llvm-project/mlir/include/mlir/Interfaces/SideEffectInterfaces.td

## Purpose
This TableGen file defines MLIR's memory effect interface and common side-effect/speculation traits. It builds on `SideEffectInterfaceBase.td` to let operations statically or dynamically report memory allocation, free, read, and write behavior.

## Important APIs/Data Structures
Key definitions are `MemoryEffectsOpInterface`, `MemoryEffect`, `MemoryEffects`, `MemAlloc`, `MemFree`, `MemRead`, `MemWrite`, `NoMemoryEffect`, `RecursiveMemoryEffects`, `ConditionallySpeculatable`, `AlwaysSpeculatable`, `RecursivelySpeculatable`, and `Pure`. Effects can be assigned resources, stages, and full/partial ranges.

## Control Flow
Operations either implement `MemoryEffectOpInterface` dynamically or attach static `MemoryEffects` traits. Speculation traits inject implementations of `getSpeculatability`, while `ConditionallySpeculatable` allows op-specific logic. `Pure` combines always-speculatable behavior with no memory effects.

## Dependencies
The file includes `mlir/Interfaces/SideEffectInterfaceBase.td` and references C++ classes from `SideEffectInterfaces.h`, including `MemoryEffects::*`, resources, and `Speculation::Speculatability`.

## Integration Points
ODS operation definitions use these traits to communicate side effects to canonicalization, dead code elimination, scheduling, hoisting, and speculation. Dialects can annotate ops with no memory effects, recursive memory effects, or explicit memory read/write behavior.

## Risks
`NoMemoryEffect` does not imply absence of undefined behavior; speculatability is modeled separately. `RecursiveMemoryEffects` means effects derive from nested ops and must be handled by recursive query utilities. Static effect annotations that omit a real effect can make DCE or motion unsound.

## Test/Build Signals
Tests should cover static memory effect traits, dynamic `getEffects`, recursive effects, `Pure` behavior, conditional speculation, and stage/resource metadata generation. Build success requires generated interface code from the base and concrete TableGen files.

# Research: sources/llvm-project/mlir/include/mlir/Interfaces/SideEffectInterfaceBase.td

## Purpose
This TableGen file defines reusable base classes for MLIR side-effect interfaces. It is the generic ODS machinery used by concrete effect systems such as memory effects.

## Important APIs/Data Structures
Important TableGen classes are `Resource`, `IntrinsicResource`, `EffectOpInterfaceBase`, `EffectRange`, `SideEffect`, and `SideEffectsTraitBase`. Built-in resources include `DefaultResource` and `AutomaticAllocationScopeResource`; ranges distinguish `FullEffect` and `PartialEffect`.

## Control Flow
Concrete effect interfaces derive from `EffectOpInterfaceBase`, which generates `getEffects` and helper filters such as `getEffects<Effect>`, `hasEffect`, `onlyHasEffect`, `hasNoEffect`, and filters by value, symbol, or resource. Static effect traits are built by listing `SideEffect` decorators with effect, resource, stage, and range metadata.

## Dependencies
The file includes `mlir/IR/OpBase.td` and generates code that references C++ side-effect support classes in `SideEffectInterfaces.h`, especially `SideEffects::EffectInstance` and resources.

## Integration Points
`SideEffectInterfaces.td` uses this base to define `MemoryEffectOpInterface` and memory effect traits. Dialects can reuse the base pattern to create other effect systems with typed resources and effects.

## Risks
The base class encodes effect stage and full-region metadata; consumers that ignore those fields may over- or under-approximate ordering/conflicts. Resource strings must match C++ resource classes, so mismatches become generated-code build errors.

## Test/Build Signals
Build signals include successful generation of effect interfaces and traits from derived TableGen definitions. Tests should verify static trait effect emission, filtering by effect type/value/symbol/resource, and full vs partial resource metadata where consumed.

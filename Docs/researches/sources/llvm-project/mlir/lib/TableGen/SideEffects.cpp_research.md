# Research: sources/llvm-project/mlir/lib/TableGen/SideEffects.cpp

## Purpose
This file implements wrappers for MLIR side-effect TableGen decorations. It exposes effect metadata used by operation generators and trait handling.

## Important APIs/data structures
`SideEffect` exposes effect name, base effect name, interface trait name, resource, stage, and full-region flag. `SideEffectTrait` exposes its list of effect decorators and base effect name. Both provide `classof()` helpers so LLVM casting can distinguish side-effect decorators/traits from generic operator variable decorators or traits.

## Control Flow
Getters read fields directly from the wrapped TableGen record. `getInterfaceTrait()` formats the base effect name into an interface trait name. `SideEffect::classof()` checks whether an `Operator::VariableDecorator` derives from the `SideEffect` class. `SideEffectTrait::classof()` checks trait records for `SideEffectTrait`.

## Dependencies
The file depends on `mlir/TableGen/SideEffects.h`, LLVM `Twine`, and LLVM TableGen `Record` APIs.

## Integration Points
Operation generators use side-effect decorations to emit memory-effect interfaces, effect instances, and verifier/trait declarations. `Operator` exposes variable decorators for operands/results, and this file classifies the side-effect subset.

## Risks
The implementation is field-name and superclass-name sensitive. Side-effect stages/resources are read as raw TableGen values, so malformed records surface later in generated code or verifier generation.

## Test/build signals
Generated op tests for side-effect interfaces and compilation of dialects with side-effect traits are practical signals. Changed interface trait names or missing effects would alter generated C++.

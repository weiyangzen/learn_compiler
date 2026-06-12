# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-side-effects.td

## Purpose
This file tests generated memory side-effect interface implementations for operations with operand, attribute, result, and operation-level effects.

## Important APIs/Data Structures
It defines `TEST_Dialect`, `TEST_Op`, a `CustomResource`, `SideEffectOpA`, and `SideEffectOpB`. `SideEffectOpA` attaches `MemRead`, `MemWriteAt<1, FullEffect>`, symbol attribute effects, optional symbol effects, and `MemAlloc<CustomResource, 0>` on a result. `SideEffectOpB` uses operation-level `MemoryEffects<[MemWrite<CustomResource, 0>]>`.

## Control Flow
`mlir-tblgen -gen-op-defs` emits `getEffects` methods. FileCheck verifies loops over operand/result ranges, use of `getODSOperandIndexAndLength` and `getODSResultIndexAndLength`, optional attribute guards, symbol attribute effect emission, and custom/default resource selection.

## Dependencies
The file includes `mlir/Interfaces/SideEffectInterfaces.td`, which provides dialect, op, memory effect, resource, and trait definitions needed for side-effect generation.

## Integration Points
This test integrates ODS side-effect annotations with generated C++ implementations of `MemoryEffectOpInterface`. It ensures analyses and passes querying memory effects receive correct value, attribute, result, stage, full-effect, and resource information.

## Risks
The test assumes exact emitted C++ structure. Any helper abstraction or formatting change can affect checks. Missing optional attribute guards would be a runtime correctness issue because absent attributes must not emit effects.

## Test/Build Signals
The run line is `mlir-tblgen -gen-op-defs -I %S/../../include %s | FileCheck %s`. Passing confirms generated `getEffects` code covers all annotated effect sites.

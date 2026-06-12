# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/uArch/uArchBase.h

## Purpose

`uArchBase.h` provides the abstract micro-architecture model used by XeGPU target-aware transforms and verifiers.

## Important APIs and Data Structures

Core enums include `InstructionScope`, `InstructionKind`, `RegisterFileMode`, `RegisterFileType`, `CacheHierarchyLevel`, and `MMAOpndKind`. Data structures include `Instruction`, `RegisterFileInfo`, `CacheInfo`, `uArch`, `SharedMemory`, and `XeCoreInfo`. Interfaces include `MMAInstructionInterface`, `LoadGatherInstructionInterface`, and `StoreScatterInstructionInterface`.

## Control Flow

Concrete architectures construct a `uArch` with a registry of instruction objects. Clients query whether an instruction kind is supported, retrieve instruction metadata, and call interface methods for shape/type validation or lane load/store limits.

## Dependencies

It depends on MLIR `Type`, LLVM `SmallVector`, `SmallDenseMap`, and standard utility headers. Concrete architectures supply actual instruction implementations.

## Integration Points

This file is the base layer consumed by `IntelGpuXe2.h`, layout setup utilities, XeGPU op verifiers, and target-aware lowering decisions. `Instruction::toString` connects enum values back to XeGPU op names.

## Risks

The instruction registry stores raw pointers to instruction singletons and asserts when queried for unsupported kinds. `parseInstructionKind` currently recognizes only `dpas`, so string parsing coverage is incomplete relative to `toString`. Interface methods are pure virtual and require every concrete instruction to maintain compatible semantics.

## Test/Build Signals

Signals include successful compilation of concrete uArch classes, tests that supported instruction queries match registry contents, shape/type validation tests through `MMAInstructionInterface`, and defensive tests for unsupported instruction paths.

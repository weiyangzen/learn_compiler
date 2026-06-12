# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/uArch/IntelGpuXe2.h

## Purpose

`IntelGpuXe2.h` defines Intel Xe2-family micro-architecture descriptions and instruction capability models used by XeGPU layout and legality logic.

## Important APIs and Data Structures

The file defines `Xe2Plus`, block IO instruction classes, DPAS and scaled DPAS instruction classes, SPIR-V gather/scatter instruction classes, and uArch singleton instances for PVC, BMG, and CRI. Capability APIs report supported block width/height/count combinations, packed format bit sizes, supported MMA shapes/types, K/M/N sizes, type compatibility, and subgroup size.

## Control Flow

Clients call `getUArch("pvc"|"bmg"|"cri")`, retrieve an instruction by `InstructionKind`, cast to the expected interface, and query hardware support. DPAS validation combines operand matrix shapes with element type rules. Block IO support is selected from static lookup tables keyed by element size, transform, transpose, and up-conversion flags.

## Dependencies

It depends on `uArchBase.h`, builtin MLIR types, type utilities, LLVM containers, debug logging, and Intel/OpenCL/SPIR-V instruction constraints embedded in static tables.

## Integration Points

Layout setup and verifier code use this file to choose legal DPAS, DPAS MX, block load/store/prefetch, and gather/scatter layouts. It also interprets chip strings discovered by XeGPU utility code.

## Risks

Capability tables are hardware contracts; stale or placeholder values can miscompile or reject legal programs. CRI explicitly reuses BMG core information as a placeholder. Some validation paths assert on unsupported types, so callers must filter low-precision scaled DPAS carefully.

## Test/Build Signals

Signals include compilation of inline capability definitions, unit tests for `getUArch`, verifier tests for supported and unsupported DPAS/DPAS MX combinations, block IO legality tests for transform/transpose/up-conversion, and layout propagation tests across PVC/BMG/CRI chips.

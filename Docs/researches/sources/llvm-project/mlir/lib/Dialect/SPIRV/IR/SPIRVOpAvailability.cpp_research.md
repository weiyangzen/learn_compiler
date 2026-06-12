# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVOpAvailability.cpp

## Purpose
This file wires TableGen-generated SPIR-V operation availability implementations into the dialect. It provides version, extension, and capability query support for SPIR-V ops through generated interfaces.

## Important APIs/data structures
There are no hand-written functions beyond namespace/include structure. The important artifacts are generated `SPIRVAvailability.cpp.inc` and `SPIRVOpAvailabilityImpl.inc`, which implement operation availability interfaces declared by SPIR-V op definitions.

## Control Flow
Compilation includes the generated availability query definitions globally, then includes generated operation-specific interface implementations inside `namespace mlir::spirv`.

## Dependencies
It depends on `SPIRVOps.h` and generated availability include files.

## Integration Points
Availability interfaces are consumed by target environment checks, conversion/legalization, and diagnostics that need to know which SPIR-V version, extensions, or capabilities an op requires.

## Risks
The file is generated-code glue; risks come from generation drift or missing generated files. If op TableGen availability metadata is wrong, this wrapper will compile but expose incorrect capability/version requirements.

## Test/build signals
Build directly validates that generated availability includes exist and match the current op declarations. Runtime/verifier tests should exercise representative op availability queries against target environments with and without required capabilities or extensions.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUDialect.h

## Purpose

This C++ header declares the AMDGPU dialect entry point and includes generated declarations for AMDGPU attributes, types, and operations.

## Important APIs and Data Structures

The header includes generated `AMDGPUDialect.h.inc`, `AMDGPUAttrs.h.inc`, `AMDGPUTypes.h.inc`, and `AMDGPU.h.inc`. It declares custom parser/printer helpers for the `custom<MNKDimensionList>` assembly format used by WMMA/MFMA-style operations: `parseMNKDimensionList` and `printMNKDimensionList`.

## Control Flow

Consumers include this header to access AMDGPU dialect classes. Generated declarations provide C++ classes for attributes, types, and operations. Custom assembly parsing routes dimension lists through `parseMNKDimensionList`; printing emits dimensions via `OpAsmPrinter::printDimensionList`.

## Dependencies

The header depends on MLIR bytecode, builtin types, dialect, op definition, infer type, side-effect, and view-like interfaces, plus AMDGPU generated fragments and enum declarations.

## Integration Points

This is the main C++ include for AMDGPU IR users, conversion passes, transformations, parsers, and tests. It bridges TableGen-generated AMDGPU definitions with hand-written helper APIs.

## Risks

Generated include ordering matters: dialect, enums, attrs, types, and ops must be available in the right sequence. Custom parser/printer signatures must match the TableGen assembly format hooks.

## Test and Build Signals

Build signals include generated fragment availability and successful inclusion by AMDGPU users. Test signals include parsing/printing AMDGPU matrix operations with `MxNxK` dimension lists and constructing generated op/attr/type C++ classes.

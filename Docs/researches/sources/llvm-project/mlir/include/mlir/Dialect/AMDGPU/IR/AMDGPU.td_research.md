# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPU.td

## Purpose

`AMDGPU.td` is the top-level TableGen include for the AMDGPU dialect operation definitions.

## Important APIs and Data Structures

The file includes `mlir/Dialect/AMDGPU/IR/AMDGPUOps.td` inside an include guard. It does not define operations directly; it aggregates the operation definitions for downstream TableGen invocations.

## Control Flow

TableGen targets include this file, which in turn loads `AMDGPUOps.td` and all base, attribute, enum, and type definitions required by those ops.

## Dependencies

Its direct dependency is `AMDGPUOps.td`. Semantic dependencies are the AMDGPU dialect base, attributes, enums, types, and interfaces pulled in transitively by the ops file.

## Integration Points

This is the conventional entry point used to generate AMDGPU op declarations, definitions, documentation, and related include fragments.

## Risks

If this aggregate include stops matching the actual op definition file, generated `AMDGPU.h.inc` content can disappear or become stale. Include guards must remain unique to avoid accidental multiple-definition behavior in TableGen.

## Test and Build Signals

Build signals include TableGen successfully processing this file and generating AMDGPU operation include fragments. Test signals are indirect through parsing/verifying AMDGPU operations generated from `AMDGPUOps.td`.

# Research: sources/llvm-project/mlir/test/python/dialects/transform_vector_ext.py

## Purpose

`transform_vector_ext.py` verifies vector transform extension pattern builders, including non-configurable, configurable, and enum-configurable vector lowering patterns.

## Important APIs/Data Structures

It uses `transform.ApplyPatternsOp` and vector pattern descriptors such as transfer permutation lowering, transfer-to-SCF lowering, contraction lowering, multi-reduction lowering, transpose lowering, shape cast lowering, and unroll/vector-to-LLVM-related pattern ops.

## Control Flow

The helper creates an apply-patterns region and each test fills it with a set of vector pattern descriptors. The output is printed for FileCheck.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and `mlir.dialects.transform.vector`.

## Integration Points

The file ensures vector rewrite pattern descriptors can be assembled from Python inside transform apply-patterns operations.

## Risks

Pattern descriptors often take enum and integer configuration attributes; Python enum conversion and default handling are likely change points. The test does not run the patterns.

## Test/Build Signals

FileCheck validates descriptor operation names and configuration attributes emitted under the lit Python run.

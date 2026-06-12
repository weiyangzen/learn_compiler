# Research: sources/llvm-project/mlir/test/CAPI/quant.c

Purpose
This file tests the Quant dialect C API for all exposed quantized type families, including hierarchy checks and construction of any, uniform, per-axis, sub-channel, and calibrated types.

Important APIs/data structures
Core APIs include `mlirTypeIsAQuantizedType`, `mlirAnyQuantizedTypeGet`, `mlirUniformQuantizedTypeGet`, `mlirUniformQuantizedPerAxisTypeGet`, `mlirUniformQuantizedSubChannelTypeGet`, and `mlirCalibratedQuantizedTypeGet`. It also uses dense elements attributes to hold sub-channel scales and zero points.

Control flow
`main` registers the quant dialect and runs independent test functions. The tests parse reference type strings, construct equivalent C API objects, inspect flags, storage ranges, scales, zero points, dimensions, and min/max values, then compare and dump the constructed type.

Dependencies
The test depends on Quant, builtin attributes, builtin types, and core IR C headers.

Integration points
The executable is run as `mlir-capi-quant-test` under lit and is also included in `MLIR_TEST_DEPENDS` by the top-level MLIR test CMake file.

Risks
Floating point printer formatting is part of the oracle. Sub-channel construction rejects non-dense scale/zero-point containers, so attribute kind validation is a key behavioral edge.

Test/build signals
`FileCheck` verifies hierarchy booleans, numeric accessors, null illegal sub-channel construction, type equality, and canonical textual dumps.

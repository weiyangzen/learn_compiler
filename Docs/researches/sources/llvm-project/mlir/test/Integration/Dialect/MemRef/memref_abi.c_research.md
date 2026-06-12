# Research: sources/llvm-project/mlir/test/Integration/Dialect/MemRef/memref_abi.c

## Purpose
This integration test validates the C ABI for dynamically shaped 2D memrefs by linking C code against MLIR-generated LLVM object code and calling both the lowered function ABI and the `_mlir_ciface_*` wrapper ABI.

## Important APIs/Data Structures
The C side declares `add_memref` with expanded memref descriptor arguments and `_mlir_ciface_add_memref` with pointer-to-descriptor arguments. It defines `memref_2d_descriptor` with allocated pointer, aligned pointer, offset, sizes, and strides. The embedded MLIR function `@add_memref` uses `memref.dim`, nested `affine.for`, `memref.load`, `arith.addf`, and `affine.store`.

## Control Flow
RUN lines split embedded MLIR to `%t/input.mlir`, lower it through affine/SCF/memref/func/arith/cf-to-LLVM passes, translate to LLVM IR, compile to an object with `llc`, compile and link the C file, execute it, and FileCheck output. At runtime, C initializes two arrays, calls `add_memref` directly with expanded ABI fields, checks result `42` and mutated array values, resets arrays, builds two descriptor structs, calls `_mlir_ciface_add_memref`, and checks the same result and mutation.

## Dependencies
It depends on `split-file`, `mlir-opt`, `mlir-translate`, `llc`, `%host_cc`, the MLIR LLVM lowering pipeline, and host object linking.

## Integration Points
The test bridges MLIR lowering, LLVM object generation, C compilation, and runtime ABI compatibility. It documents expected memref calling conventions for C integration.

## Risks
Stride values must match array layout; here stride for the second dimension is passed as `0`, which is unusual and relies on how the lowered loop indexes are exercised. ABI or wrapper naming changes would break direct declarations.

## Test/Build Signals
Passing output shows `Before`, `Result: 42`, transformed `After`, `Result2: 42`, and transformed `After2` arrays matching FileCheck.

# Research: sources/llvm-project/mlir/lib/ExecutionEngine/RunnerUtils.cpp

## Purpose
This file provides C-callable debugging and verification utilities for MLIR runner programs that have a C++ runtime. It prints memref metadata and contents, returns a nanosecond timestamp, and compares actual versus expected memrefs for several scalar and complex element types.

## Important APIs/data structures
The public ABI consists of `_mlir_ciface_printMemrefShape*`, `_mlir_ciface_printMemref*`, `_mlir_ciface_verifyMemRef*`, plain `printMemref*`, plain `verifyMemRef*`, and `_mlir_ciface_nanoTime`. It uses `UnrankedMemRefType`, `DynamicMemRefType`, `StridedMemRefType`, `Vector2D`, `f16`, `bf16`, and `impl::{index_type, complex32, complex64}` from `RunnerUtils.h`.

## Control Flow
Shape printers convert unranked descriptors to dynamic memrefs and emit metadata. Content printers forward descriptors to `impl::printMemRef`. Plain `printMemref*` and `verifyMemRef*` wrappers synthesize unranked descriptors from a rank and raw pointer, then call the `_mlir_ciface_` entry points. Verification returns the result from `impl::verifyMemRef`. `_mlir_ciface_nanoTime` reads `std::chrono::high_resolution_clock` and returns epoch nanoseconds.

## Dependencies
The file depends on `mlir/ExecutionEngine/RunnerUtils.h` and `<chrono>`. Most actual printing and verification logic lives in the included runner utility implementation, while this file mainly binds concrete element types to stable C symbols.

## Integration Points
MLIR examples, tests, and JIT executions call these functions from generated code via `_mlir_ciface_` conventions or direct helper names. The exported symbols are especially useful in `mlir-cpu-runner` style tests where generated code needs to inspect or compare runtime memrefs.

## Risks
These utilities depend on C++ iostreams and runtime support, so they are not suitable for targets without a C++ runtime. The static assertion fixes `impl::index_type` to `uint64_t`; a mismatch with generated code would be caught at build time. The plain pointer wrappers trust that the raw pointer really points to a valid unranked memref descriptor payload for the supplied rank.

## Test/build signals
Build signals include successful compilation against `RunnerUtils.h` and the index type assertion. Runtime tests should check printed shapes/contents for ranked and unranked memrefs, verify success/failure return codes, half/bfloat/complex coverage, and that `_mlir_ciface_nanoTime` links and returns a changing timestamp.

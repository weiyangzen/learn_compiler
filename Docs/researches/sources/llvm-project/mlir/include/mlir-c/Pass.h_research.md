# Research: sources/llvm-project/mlir/include/mlir-c/Pass.h

## Purpose
This header declares the MLIR C API for pass managers, nested operation pass managers, textual pass pipelines, diagnostics-oriented printing/timing/statistics, and externally implemented passes.

## Important APIs/Data Structures
- Opaque handles: `MlirPass`, `MlirExternalPass`, `MlirPassManager`, and `MlirOpPassManager`.
- Pass manager APIs create, destroy, run, nest, add passes, parse pipelines, and print pipelines.
- Configuration APIs enable IR printing, verifier, timing, and statistics.
- `MlirExternalPassCallbacks` defines construct, destruct, initialize, clone, and run callbacks.
- `mlirCreateExternalPass` registers a C-defined pass with metadata, dependent dialects, and callbacks.

## Control Flow
Clients create a pass manager, optionally nest op pass managers, add owned passes or parse a pipeline, configure diagnostics/timing/statistics, run on an operation, and destroy the manager. External passes are called by the pass manager through their callback lifecycle.

## Dependencies
It depends on `mlir-c/IR.h` and `mlir-c/Support.h`.

## Integration Points
This header is the main C bridge into MLIR pass infrastructure and supports language bindings or plugins that define passes outside C++.

## Risks
Added passes transfer ownership to the manager. External pass callbacks must all be valid where required; failure signaling is only legal during the run callback. Anchor operation names must match the IR being processed.

## Test/Build Signals
Signals include pipeline parse/print tests, pass manager run success/failure tests, verifier and IR printing behavior, statistics/timing enablement, and external pass lifecycle tests including clone and failure signaling.

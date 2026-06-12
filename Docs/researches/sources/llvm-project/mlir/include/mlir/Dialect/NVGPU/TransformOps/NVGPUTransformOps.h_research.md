# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/TransformOps/NVGPUTransformOps.h

## Purpose
Declares generated NVGPU transform dialect extension operations and the registration entry point for the extension.

## Important APIs/data structures
Includes transform attributes, transform dialect, transform interfaces, op implementation support, and region kind interface. It forward-declares transform handles, `linalg::LinalgOp`, and `scf::ForOp`, declares `nvgpu::registerTransformDialectExtension(DialectRegistry &)`, and includes generated op classes.

## Control flow
Runtime flow is registration-based. The actual transform operations expose generated classes and custom apply methods implemented elsewhere.

## Dependencies
Depends on Transform dialect headers, MLIR IR support, generated `NVGPUTransformOps.h.inc`, and forward-declared payload op types used by transform methods.

## Integration points
Transform scripts include these ops to request NVGPU conversion patterns, async grouping, software pipelining, matmul-to-MMA rewrites, and copy-to-TMA rewrites.

## Risks
The extension must be registered before parsing or interpreting transform IR using NVGPU ops. Custom methods declared in TableGen must match C++ definitions.

## Test/build signals
Compilation of generated op declarations, transform dialect extension registration tests, and parser/printer tests for NVGPU transform ops are key signals.

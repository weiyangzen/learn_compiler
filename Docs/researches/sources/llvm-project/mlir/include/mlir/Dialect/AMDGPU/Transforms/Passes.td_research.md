# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/Transforms/Passes.td

## Purpose
Defines AMDGPU dialect transform passes for TableGen-generated pass declarations, registration, options, dependencies, C API, and documentation.

## Important APIs/data structures
Declares `amdgpu-emulate-atomics`, `amdgpu-resolve-strided-metadata`, and `amdgpu-maskedload-to-load`. The atomic emulation pass has a `chipset` string option defaulting to `gfx000`.

## Control flow
No runtime code lives here. TableGen converts each `Pass` record into C++ pass declarations, option structs, registration code, and pass docs.

## Dependencies
Uses `mlir/Pass/PassBase.td`. Pass records list dependent dialects: control-flow, arith, vector, memref, and scf depending on the pass.

## Integration points
`Passes.h` imports generated declarations. Pipelines can invoke the pass names directly, while C++ code can use generated constructors and option plumbing.

## Risks
Descriptions contain typos (`rrewrites`, `expnad`, `trasfer`), which do not affect code generation but degrade docs. Missing dependent dialect entries can cause runtime materialization failures in pass pipelines.

## Test/build signals
TableGen generation should produce AMDGPU pass headers and docs. MLIR pass tests should confirm command-line options and dependent dialect loading for each pass.

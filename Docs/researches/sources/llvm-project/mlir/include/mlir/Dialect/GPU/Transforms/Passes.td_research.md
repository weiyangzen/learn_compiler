# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Transforms/Passes.td

## Purpose
Defines GPU dialect passes and their command-line options for TableGen-generated pass declarations, registration, C API wrappers, and documentation.

## Important APIs/data structures
Passes include launch index sinking, kernel outlining, async region conversion, parallel loop mapping, barrier elimination, memref decomposition, module-to-binary serialization, and target attachment passes for NVVM, ROCDL, SPIR-V, and XeVM. Options capture data layout, mapping policy, toolkit/link files, compilation format, target triples/chips/features, ABI, math flags, diagnostics, and verification controls.

## Control flow
TableGen emits constructors and registration from these definitions. At runtime, tools parse options, construct passes, and run them over the declared operation anchor such as `ModuleOp`, `func::FuncOp`, or generic operations.

## Dependencies
Includes `mlir/Pass/PassBase.td`. Individual pass definitions declare dependent dialects such as GPU, DLTI, async, memref, affine, SCF, and control-flow.

## Integration points
`Transforms/CMakeLists.txt` generates `Passes.h.inc` from this file. `Transforms/Passes.h` includes generated declarations and registration macros. Pipeline declarations in `Pipelines/Passes.h` compose these passes.

## Risks
Option defaults encode target assumptions such as `sm_75`, `gfx900`, ABI `600`, and fatbin output. Documentation examples must match actual pass names; one ROCDL example text references `--nvvm-attach-target`, which can be confusing.

## Test/build signals
TableGen should generate pass declarations and docs. `mlir-opt --pass-pipeline` tests should check all pass names and option parsing, especially target attachment and `gpu-module-to-binary` formats.

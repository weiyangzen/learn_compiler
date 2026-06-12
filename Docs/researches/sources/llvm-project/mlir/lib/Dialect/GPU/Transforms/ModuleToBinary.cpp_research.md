# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/ModuleToBinary.cpp

## Purpose
Transforms `gpu.module` operations into `gpu.binary` operations by invoking each module target attribute's serialization hooks and packaging produced objects.

## Important APIs/data structures
Core APIs are `GpuModuleToBinaryPass::runOnOperation`, `moduleSerializer`, and `mlir::gpu::transformGpuModulesToBinaries`. It uses `gpu::TargetOptions`, `CompilationTarget`, `TargetAttrInterface`, `SerializedObject`, and `OffloadingLLVMTranslationAttrInterface`.

## Control Flow
The pass parses the requested target format string, lazily constructs a nearest-symbol-table callback, packages link files and command options into `TargetOptions`, then serializes each nested `gpu::GPUModuleOp`. `moduleSerializer` requires target attributes, serializes every target, creates target-specific object attributes, emits a `gpu.binary` after the module, and erases the original module.

## Dependencies
Depends on the GPU dialect, generated pass options, LLVM `StringSwitch`, and target attributes registered by target-attachment passes.

## Integration Points
Runs after target attachment and before offloading or host translation. The offloading handler can be passed globally or read from the GPU module itself.

## Risks
Modules without target attributes fail. Serialization and object creation are delegated to target attributes, so diagnostics depend on backend implementations. Invalid compilation-target strings fail early.

## Test/build signals
Tests should cover all accepted format aliases, missing targets, multiple targets, module-local offloading handlers, link-file propagation, and nested module traversal.

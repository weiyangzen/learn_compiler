# Research: sources/llvm-project/mlir/include/mlir/Target/LLVM/XeVM/Utils.h

## Purpose
Declares XeVM GPU serialization support for Intel GPU targets, including bitcode loading and native compilation through ocloc.

## Important APIs/Data Structures
`xevm::SerializeGPUModuleBase` derives from `LLVM::ModuleToObject`, stores `XeVMTargetAttr`, `librariesToLink`, and `gpu::TargetOptions`. APIs include `getTarget()`, `loadBitcodeFiles()`, `getGPUModuleOp()`, `compileToBinary()`, `findTool()`, and ocloc tool/library compilation paths guarded by `MLIR_XEVM_OCLOC_LIB_AVAILABLE`.

## Control Flow
Serialization translates the GPU module through LLVM IR, links requested bitcode libraries, then compiles assembly/input text to native code using either the ocloc command-line tool or in-process libocloc when linked.

## Dependencies
Depends on GPU dialect, XeVM dialect, MLIR attributes, and `ModuleToObject`. Runtime depends on ocloc availability and Intel GPU target options.

## Integration Points
Integrated by XeVM target attribute implementations and GPU offload pipelines targeting Intel GPU code objects.

## Risks
Tool discovery, temporary-file based compilation, and optional libocloc availability are environment-sensitive. Target-option mismatches can surface as external compiler failures.

## Test/Build Signals
Signals include XeVM serializer tests, ocloc discovery/compilation tests where available, and GPU module pipelines producing XeVM binary output.

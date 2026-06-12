# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/NVVMAttachTarget.cpp

## Purpose
Implements the pass that attaches `#nvvm.target` attributes to matching GPU modules for NVIDIA/NVVM compilation.

## Important APIs/data structures
Defines `NVVMAttachTarget`, generated from `GpuNVVMAttachTargetBase`. It builds `NVVMTargetAttr`, optional flag `DictionaryAttr`s, command option arrays, and link-library arrays.

## Control Flow
`getFlags` collects unit flags for fast math, flush-to-zero, compiler diagnostics, and tokenized `ptxas` command options. `runOnOperation` constructs the target attribute, walks regions for `gpu::GPUModuleOp`, filters by optional regex, appends the target to `targets`, uniquifies, and writes the array back.

## Dependencies
Depends on GPU dialect, NVVM dialect and target support, pass infrastructure, builders, and LLVM regex.

## Integration Points
Prepares modules for `gpu-module-to-binary` by adding the target attribute consumed by NVVM serialization. It declares `NVVM::NVVMDialect` as a dependent dialect.

## Risks
Regex filtering can silently skip modules. `llvm::unique` only removes adjacent equal attributes, so complete deduplication depends on ordering and attribute equality. Command option tokenization must preserve backend expectations.

## Test/build signals
Tests should check flag dictionaries, ptxas options, link libraries, module matcher behavior, duplicate target behavior, and `verifyTarget` propagation.

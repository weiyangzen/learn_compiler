# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCUtilsGPU.h

## Purpose
`OpenACCUtilsGPU.h` declares GPU-dialect-specific helpers for OpenACC lowering. It centralizes creation and lookup of the GPU module that will contain generated OpenACC device kernels.

## Important APIs/Data Structures
- `kDefaultGPUModuleName` is the default GPU module symbol name, `acc_gpu_module`.
- `getOrCreateGPUModule(ModuleOp mod, bool create, llvm::StringRef name)` returns an existing or newly created `gpu::GPUModuleOp`, or `std::nullopt` if creation is disabled and no module is found.

## Control Flow
The utility searches the enclosing MLIR `ModuleOp` for a GPU module with the requested name. If missing and `create` is true, it inserts one; otherwise it reports absence through `std::optional`.

## Dependencies
The header includes `mlir/Dialect/GPU/IR/GPUDialect.h`, builtin ops, and C++ `optional`. It depends on the GPU dialect being available in builds that include OpenACC GPU lowering utilities.

## Integration Points
OpenACC-to-GPU lowering and kernel outlining use this helper to consistently place generated GPU functions. `acc.compute_region` attributes for `kernel_module_name` can align with the module produced here.

## Risks
Module naming collisions can occur if downstream passes use the same default name for different purposes. Creation order matters for symbol visibility and pass pipelines that assume the GPU module already exists. Callers using `create=false` must handle `std::nullopt` explicitly.

## Test/Build Signals
Build success validates GPU dialect dependencies. Tests should cover lookup of an existing named module, creation with default and custom names, and no-create behavior when the module is absent.

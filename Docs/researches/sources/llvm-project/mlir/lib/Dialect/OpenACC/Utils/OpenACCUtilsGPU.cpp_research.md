# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Utils/OpenACCUtilsGPU.cpp

## Purpose
Provides GPU-dialect-dependent OpenACC utility for finding or creating the module-level GPU module used for OpenACC device code.

## Important APIs/data structures
The main API is `mlir::acc::getOrCreateGPUModule(ModuleOp mod, bool create, llvm::StringRef name)`. It uses `gpu::GPUModuleOp`, `gpu::GPUDialect::getContainerModuleAttrName`, `SymbolTable`, `OpBuilder`, and `kDefaultGPUModuleName`.

## Control Flow
The helper normalizes an empty name to the default GPU module name, looks up an existing GPU module in the parent module symbol table, returns nullopt if not found and creation is disabled, otherwise marks the parent module as a GPU container, creates a `gpu.module`, inserts it at the end of the module body through the symbol table, and returns it.

## Dependencies
Depends on OpenACC GPU utility declarations, GPU dialect definitions, and MLIR symbol table support.

## Integration Points
Consumed by `OpenACCSupport` and passes that need a device module, including routine-to-GPU-function and declare GPU module insertion.

## Risks
The default insertion point is the end of the module body, which may matter for textual order-sensitive tests. Existing modules are matched only by symbol name. The parent module is mutated with the GPU container attribute when creation occurs.

## Test/build signals
Tests should cover lookup-only mode, default naming, custom naming, new module creation, container attribute addition, and avoiding duplicate GPU modules.

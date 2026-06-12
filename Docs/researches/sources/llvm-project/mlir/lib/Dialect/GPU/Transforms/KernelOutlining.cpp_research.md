# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/KernelOutlining.cpp

## Purpose
Implements GPU launch outlining and launch-index sinking. It converts `gpu.launch` bodies into kernel `gpu.func` operations inside `gpu.module`s and rewrites launches to `gpu.launch_func`.

## Important APIs/data structures
Important helpers include `sinkOperationsIntoLaunchOp`, `outlineKernelFunc`, `outlineKernelFuncImpl`, `convertToLaunchFuncOp`, `injectGpuIndexOperations`, and `maybeConstantDimsAttr`. Passes are `GpuLaunchSinkIndexComputationsPass` and `GpuKernelOutliningPass`. It uses `SetVector<Value>`, `IRMapping`, `SymbolTable`, `gpu::KernelDim3`, and `DataLayoutSpecInterface`.

## Control Flow
The sinking pass finds values used in a launch but defined above it, recursively clones side-effect-free beneficiary computations into the launch, and rewrites only launch-local uses. The outlining pass walks symbol ops, outlines each launch body into a kernel function, injects block/thread/grid dimension ops, maps attributions and external operands, creates or reuses a GPU module, clones callees referenced by symbol uses, then replaces the launch with a launch function op.

## Dependencies
Depends on GPU, Arith, ControlFlow, DLTI, MemRef, RegionUtils, parser support for data layout attributes, and symbol-table infrastructure.

## Integration Points
This pass is the bridge from region-form GPU launches to symbol-form GPU kernels consumed by target attachment and module-to-binary passes. It also marks the parent module with the GPU container-module attribute after outlining.

## Risks
Nested symbol references into parent modules are rejected because outlined modules cannot resolve them. Sinking only handles a narrow set of likely index computations. Constant grid/block/cluster bounds are attached only when all dimensions fold to constants.

## Test/build signals
Tests should cover generated kernel signatures, cluster operands, workgroup/private attributions, data layout attachment, callee cloning, pre-named modules/functions, async/cooperative launch attributes, and diagnostic behavior for unsupported nested symbols.

# Research: sources/llvm-project/mlir/lib/Dialect/GPU/IR/GPUDialect.cpp

## Purpose

`GPUDialect.cpp` implements the core MLIR GPU dialect runtime-facing IR behavior: dialect initialization, custom type parsing/printing, operation builders, parsers, printers, verifiers, folders, canonicalization patterns, and GPU target/object attributes. It is the central implementation file behind GPU launch syntax, GPU kernel functions/modules, async token handling, memory attributions, subgroup/MMA operations, and target binary metadata.

## Important APIs/data structures

- Mapping attributes `GPUBlockMappingAttr`, `GPUWarpgroupMappingAttr`, `GPUWarpMappingAttr`, `GPUThreadMappingAttr`, and `GPULaneMappingAttr` expose `getMappingId`, `isLinearMapping`, and `getRelativeIndex` for transform lowering of `scf.forall`.
- `GPUMappingMaskAttr` creates IR for logical-id remapping and active-id predicates from a 64-bit physical-id mask.
- `MMAMatrixType` stores a two-dimensional matrix fragment shape, element type, and operand role string (`AOp`, `BOp`, or `COp`).
- `GPUDialect::initialize` registers GPU types, operations, attributes, the inliner interface, and promised external interfaces for buffer deallocation, value bounds, and indexed access.
- `LaunchOp`, `LaunchFuncOp`, `GPUFuncOp`, `GPUModuleOp`, `BinaryOp`, `MemcpyOp`, `WaitOp`, `AllocOp`, `DynamicSharedMemoryOp`, `WarpExecuteOnLane0Op`, and subgroup operations all receive custom implementation here.
- `TargetOptions`, `KernelMetadataAttr`, `KernelTableAttr`, `ObjectAttr`, and `SelectObjectAttr` model target compilation options and compiled-object metadata.

## Control Flow

Dialect setup first registers types/ops/attrs and promised interfaces. Assembly parsing then routes GPU-specific types through `GPUDialect::parseType` and operation-specific custom parsers. `gpu.launch` parsing resolves async dependencies, optional cluster dimensions, block/thread size assignment, dynamic shared memory, module/function references, cooperative mode, and memory attributions before creating the launch body. Verification checks region arity, attribution address spaces, terminators, kernel symbols, launch dimensions, reduction compatibility, MMA shapes, wait/copy/alloc invariants, and target attributes. Canonicalization patterns simplify launch IDs for size-one dimensions, redundant barriers, trivial copies, waits, and `memref.dim(gpu.alloc)` uses. Target option helpers tokenize command-line strings for downstream GPU binary compilation.

## Dependencies

This file depends on MLIR core IR, parser/printer, symbol table, function interfaces, side-effect interfaces, value-bounds interfaces, and dialects such as `arith`, `math`, `memref`, and `bufferization`. It also includes generated GPU dialect, op, enum, attribute, and compilation-interface definitions. LLVM utilities provide command-line tokenization, type switches, interleaving, string saving, error handling, and sorting helpers.

## Integration Points

The dialect hooks feed nearly every GPU pass. Launch and kernel verification protect `gpu-kernel-outlining`, `gpu-to-llvm`, `gpu-module-to-binary`, and target-specific lowering pipelines. Transform ops consume mapping attributes and masks. Async-region rewriting and async lowering rely on `AsyncOpInterface` helpers such as `gpu::addAsyncDependency`. Buffer deallocation, value-bounds, and indexed-access models are declared here and implemented in separate files. Target attributes and `TargetOptions` bridge MLIR GPU modules to NVVM, ROCDL, XeVM, and other compilation backends.

## Risks

Operand segment-size maintenance is fragile for async dependencies, cluster dimensions, dynamic shared memory, kernel operands, and async objects. Launch region argument ordering must stay consistent between builders, parsers, printers, range inference, and transform rewrites. Symbol verification intentionally skips some separate-compilation cases, so type mismatches may surface later. Barrier merging must preserve scope, named-barrier identity, and memory fences. `MMAMatrixType` and warp-distributed type checks encode target assumptions that can reject otherwise plausible vector shapes. Target option tokenization mutates `cmdOptions` in `tokenizeAndRemoveSuffixCmdOptions`.

## Test/build signals

Build coverage comes from compiling the GPU dialect library and generated GPU op/attribute includes. Useful test signals include MLIR parser/printer round trips for `gpu.launch`, `gpu.func`, `gpu.binary`, object attrs, and warp ops; verifier-negative tests for invalid attributions, reductions, symbols, MMA shapes, and cluster dimensions; canonicalization tests for barriers, waits, launch IDs, copies, and alloc dims; and pipeline tests that exercise target attachment plus `gpu-module-to-binary`.


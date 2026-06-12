# Research: sources/llvm-project/mlir/lib/Conversion/XeGPUToXeVM/XeGPUToXeVM.cpp

## Purpose

This file implements the conversion pass and patterns that lower XeGPU dialect operations to XeVM, LLVM dialect, and supporting MLIR dialect operations. It translates XeGPU descriptors, block memory operations, gather/scatter operations, SLM matrix operations, prefetches, fences, DPAS/MMA operations, DPAS-Mx operations, and atomics.

## Important APIs/data structures

- `populateXeGPUToXeVMConversionPatterns` registers the conversion patterns.
- `ConvertXeGPUToXeVMPass` defines the pass, custom `LLVMTypeConverter` rules, materializations, legality, and partial conversion.
- `NdTdescOffset` describes field positions in the 8xi32 2-D tensor descriptor payload.
- `getNumericXeVMAddrSpace` maps XeGPU global/SLM memory spaces to XeVM address spaces.
- `isSharedMemRef` recognizes shared memory address spaces from integer, XeVM, or GPU workgroup attributes.
- `encodeVectorTypeTo` flattens/retypes vectors while preserving total bit width.
- Cache hint translators map XeGPU cache policies to XeVM load/store cache-control attributes.
- Pattern classes include `CreateNdDescToXeVMPattern`, `LoadStorePrefetchNdToXeVMPattern`, `LoadStoreToXeVMPattern`, `CreateMemDescOpPattern`, `LoadStoreMatrixToXeVMPattern`, `PrefetchToXeVMPattern`, `FenceToXeVMPattern`, `DpasToXeVMPattern`, `AtomicRMWToXeVMPattern`, and `DpasMxToXeVMPattern`.

## Control Flow

The pass configures `LLVMTypeConverter` with index width, vector flattening, TensorDesc and MemDesc lowering, and memref-to-integer address conversion. It adds materializations for memrefs to integer addresses, unsigned integer to signed integer bridging, vector shape/bit casts, and single-element vector/scalar conversions. XeGPU is marked illegal; XeVM, LLVM, Vector, Arith, MemRef, GPU, and Index dialects are legal. SCF structural type conversion is registered before partial conversion.

`xegpu.create_nd_desc` lowers to either a 1-D base address or an 8xi32 payload for 2-D descriptors containing base pointer, width, height, and pitch. N-D load/store/prefetch patterns inspect descriptor rank. Rank-2 operations unpack descriptor payload fields and lower to XeVM 2-D block load/store/prefetch ops, including sub-byte emulation for supported 4-bit tile shapes. Rank-1 load/store operations compute byte offsets and lower to XeVM block load/store ops.

Gather/scatter lowering expects scalarized offsets and masks, computes an LLVM pointer, and uses scalar/vector LLVM load/store guarded by `scf.if`. Matrix load/store lowering maps SLM memory descriptors to LLVM pointers and either XeVM block ops or plain LLVM load/store depending on attributes and chip support. Prefetch and fence patterns map directly to XeVM prefetch and memory fence operations.

DPAS lowering validates target chip/uArch support, checks operand/result element types against supported MMA types, constructs zero accumulators when absent, computes XeVM MMA shape/type attributes, and emits `xevm.mma`. DPAS-Mx lowering handles scale operands and bitcasts 4-bit A/B vectors to i8-packed vectors. Atomic RMW lowering loops over flattened vector lanes and emits LLVM atomic RMW operations with sequential consistency.

## Dependencies

The file depends on LLVM common conversion support, LLVM and XeVM dialects, Arith, GPU, Index, MemRef, SCF, Vector, XeGPU IR and utilities, Intel GPU uArch data, generated pass declarations, and LLVM ADT utilities. It also depends on SCF transform support for region type conversion.

## Integration Points

- This pass consumes XeGPU output from Vector-to-XeGPU or other XeGPU-producing pipelines.
- The result still contains legal Vector, Arith, MemRef, SCF, Index, GPU, XeVM, and LLVM dialect operations for later lowering stages.
- XeVM block operations preserve cache-control metadata derived from XeGPU hints.
- uArch lookup through XeGPU utilities controls DPAS legality and type support.

## Risks

- Several values are hardcoded for current target assumptions, including `systolicDepth` and `executionSize`.
- Sub-byte lowering supports only 4-bit element types and specific tile shapes.
- Rank-2 descriptor lowering has a FIXME noting that width/pitch handling may not fully represent row-major stride semantics.
- Gather/scatter lowering expects scalar offsets and masks after type conversion; vector masks or offsets fail.
- Atomic lowering asserts that the atomic kind is supported after matching; unsupported kinds must be filtered before this path.
- Materialization rules are broad and subtle; vector shape, bitcast, index-width, and single-element conversions can affect later conversion correctness.
- DPAS legality depends on chip string and uArch metadata being available.

## Test/build signals

Tests should cover 1-D and 2-D tensor descriptors, dynamic and static memref address materialization, global versus shared address spaces, block load/store/prefetch cache controls, 4-bit sub-byte emulation, SLM matrix load/store, scalarized gather/scatter with masks, fences, DPAS and DPAS-Mx type checks, and lane-wise atomic RMW lowering. Build signals include successful linkage with XeVM dialect, LLVM conversion support, SCF transform support, and XeGPU uArch utilities.

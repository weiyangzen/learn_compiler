# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/NVVMDialect.cpp

## Purpose

`NVVMDialect.cpp` implements the MLIR NVVM dialect runtime-side behavior: operation verification, custom assembly parsing/printing, builder helpers, result type inference, canonicalization, LLVM intrinsic selection, inline PTX operand mapping, dialect registration, NVVM memory-space hooks, and GPU target compatibility checks. The file is the concrete bridge between generated NVVM op/attribute declarations and the semantics needed by MLIR verification and LLVM IR lowering.

The dialect is described as GPU-specific additions layered on top of the general LLVM dialect. It intentionally allows unknown operations because not every NVVM operation is registered in this dialect implementation.

## Important APIs/data structures

- `NVVMDialect::initialize()` registers generated ops and attributes from `NVVMOps.cpp.inc` and `NVVMOpsAttributes.cpp.inc`, allows unknown ops, and declares promised interfaces for conversion to LLVM patterns and GPU target attributes.
- Operation verifiers implement semantic constraints for large groups of ops: TMA/cp.async, mbarrier, conversion, MMA, WMMA, WGMMA, ldmatrix/stmatrix, barriers, prefetch, tensor map replacement, arithmetic, tcgen05, and cluster launch control.
- `NVVM::IDArgPair` returning methods such as `getIntrinsicIDAndArgs` map MLIR ops to LLVM NVVM intrinsic IDs plus translated LLVM argument lists.
- Helper predicates `isPtrInAddrSpace`, `isPtrInGenericSpace`, `isPtrInSharedCTASpace`, and `isPtrInSharedClusterSpace` centralize address-space classification using `LLVM::LLVMPointerType`.
- `castPtrToAddrSpace` and `getParamCastedAddr` build LLVM address-space casts for lowering paths that need shared-memory or entry-parameter pointer types.
- `getNVVMCtaGroupKind` maps NVVM dialect `CTAGroupKind` values to LLVM NVVM utility enum values.
- MMA helpers such as `MmaOp::inferOperandMMAType`, `inferMMAType`, `inferMMATypeFromMNK`, `accumPtxType`, and `resultPtxType` infer PTX data encodings and fragment/register layouts from MLIR types.
- Custom assembly implementations exist for `MmaOp`, `MmaSpOp`, `MmaBlockScaleOp`, and `MmaSpBlockScaleOp`, including explicit operand segment sizing through `getOperandSegmentSizeAttr()`.
- Inline PTX hooks such as `getPtx()` and `getAsmValues()` appear on WGMMA, mbarrier, TMA predicate paths, and `InlinePtxOp`.
- `NVVMMemorySpaceAttr` implements memory-space metadata used by ptr/LLVM memory operations, with load/store validation delegated to `LLVM::detail::isValidLoadStoreImpl`.
- `NVVMTargetAttr::verify` and `NVVMTargetAttr::verifyTarget` validate target metadata and optionally walk GPU modules for `RequiresSMInterface` compatibility.

## Control Flow

The file starts with local address-space and enum conversion utilities, then defines operation verifiers in thematic clusters. Early control flow covers TMA/cp.async and mbarrier validation, including shared verifier helpers like `cpAsyncBulkTensorCommonVerifier`, `verifyTMALoadParams`, and `verifyMBarrierArriveLikeOp`. Mbarrier arrive-like operations also infer optional result types: shared-cluster pointers produce no result, other address spaces infer `i64`, and explicit empty results are accepted for backward compatibility.

Conversion operations validate supported low-precision types, rounding modes, saturation modes, relu support, stochastic rounding random bits, and source/destination element families before lowering can select an intrinsic. `PermuteOp`, `BulkStoreOp`, and `PMEventOp` add smaller mode and attribute checks.

The MMA section builds and verifies custom textual forms. `MmaOp` and `MmaSpOp` parse operand groups (`A`, `B`, `C`, plus sparse metadata and selector), infer missing multiplicand PTX type attributes, resolve variadic operand segments, and verify shape/type combinations. Block-scale variants share helpers for operand printing, type parsing, multiplicand type inference, property insertion, and intrinsic argument construction. Their verifiers restrict shape, scale vector size, block scale format, kind, and mandatory sparse `orderedMetadata`.

The matrix and warp-level sections verify `ShflOp`, WMMA load/store/mma, `LdMatrixOp`, `StMatrixOp`, `MovMatrixOp`, and `WgmmaMmaAsyncOp`. WGMMA additionally synthesizes inline PTX strings and register modifier lists when lowering through inline assembly.

The central lowering section is a long series of `getIntrinsicIDAndArgs` methods. Each method translates MLIR operands through `LLVM::ModuleTranslation::lookupValue`, appends literal flags through `llvm::IRBuilderBase`, and selects an intrinsic through direct branches, bit-indexed arrays, or multidimensional lookup tables. TMA tensor ops, mbarrier variants, conversions, prefetch, tensormap replacement, cluster launch control, and tcgen05 operations all rely on this pattern. Many tables use `llvm::Intrinsic::not_intrinsic` plus `assert` or `llvm_unreachable` to guard combinations that earlier verifiers should reject.

The file ends with dialect registration and attribute validation. Operation attributes such as `kernel`, `maxntid`, `reqntid`, `cluster_dim`, `minctasm`, `maxnreg`, `cluster_max_blocks`, and `blocksareclusters` are checked when attached. Region argument verification enforces `grid_constant` only on kernel function arguments with LLVM `byval`. Target verification checks opt level, triple, chip, link files, minimum SM version, and per-op required SM compatibility.

## Dependencies

- The primary public declaration is `mlir/Dialect/LLVMIR/NVVMDialect.h`.
- Generated implementation includes provide operation, enum, and attribute classes: `NVVMOpsDialect.cpp.inc`, `NVVMOpsEnums.cpp.inc`, `NVVMOps.cpp.inc`, and `NVVMOpsAttributes.cpp.inc`.
- MLIR infrastructure dependencies include builders, built-in attributes/types, diagnostics, dialect implementation, operation support, `FunctionOpInterface`, `LLVM::ModuleTranslation`, and data layout validation helpers.
- GPU dialect dependencies provide `gpu::GPUModuleOp`, `gpu::TargetAttrInterface`, and compilation interface integration.
- LLVM dependencies include `llvm::Intrinsic`, `llvm::IRBuilderBase`, `llvm::nvvm` utilities, NVPTX address-space constants, `TypeSwitch`, `STLExtras`, formatting, casting, and raw streams.
- The file assumes enum values generated for NVVM modes have stable ordering because lookup tables index directly by `static_cast<size_t>` and use generated `getMaxEnumValFor...` static assertions.

## Integration Points

- MLIR parser/printer integration comes from custom `parse` and `print` methods for MMA-style ops and from generated ODS classes included at the bottom.
- MLIR verifier integration is broad: each `verify()` method defines which combinations are legal before lowering and is relied on by later intrinsic table indexing.
- LLVM lowering integration is through `getIntrinsicIDAndArgs`, `getIntrinsicID`, generated conversion hooks, `LLVM::ModuleTranslation`, and `llvm::IRBuilderBase`.
- Inline PTX integration is through op-specific `getPtx()` and `getAsmValues()` implementations that define textual PTX and register read/write roles.
- Canonicalization integration is limited but present: `SubFOp` rewrites to `LLVM::FNegOp` plus `AddFOp`.
- GPU target integration is through `NVVMTargetAttr` and `RequiresSMInterface`, which reject ops requiring a higher SM version than the selected chip.
- Memory-space integration occurs through `NVVMMemorySpaceAttr`, address-space predicates, and pointer casts used by NVVM lowering and validation.

## Risks

- Intrinsic lookup tables are dense and enum-indexed. Adding or reordering generated enum values without updating tables and static assertions can silently select the wrong intrinsic or trip assertions.
- Several paths rely on verifier coverage before `llvm_unreachable` or `assert` in lowering. Incomplete verification can turn malformed IR into compiler crashes instead of diagnostics.
- Address-space handling is semantic-critical. Generic, shared CTA, shared cluster, global, constant, local, and entry parameter spaces drive both legality and intrinsic choice.
- MMA and tcgen05 logic encodes many architecture-specific shape/type/register-count rules. These are easy to desynchronize from PTX or LLVM intrinsic availability.
- Some memory-space methods for atomics, pointer casts, and int casts are deliberately unimplemented and contain assertions. New users of these hooks would expose hard failures.
- Optional-result compatibility for barrier and mbarrier ops preserves backward compatibility, but it can hide discarded results and requires downstream lowering to tolerate empty actual result lists.
- Inline PTX paths have narrower supported feature sets than intrinsic paths for some ops, so predicates and lowering mode choices must stay aligned with verifier restrictions.

## Test/build signals

- This file should be exercised by building the MLIR NVVM dialect library because it includes generated op/attr classes and references many LLVM intrinsic symbols.
- Useful test signals include MLIR verifier tests for illegal TMA dimensions, im2col offsets, mbarrier scope/address-space/result combinations, conversion rounding/type constraints, MMA shape/type mismatches, WGMMA shapes, matrix load/store result types, prefetch address-space combinations, tensor-map field replacement, and tcgen05 shape/vector restrictions.
- Translation tests should check emitted LLVM intrinsic names/IDs and argument ordering for cp.async/TMA, mbarrier, conversion, prefetch, tensormap, cluster launch control, and tcgen05 variants.
- Assembly round-trip tests are important for the custom MMA parsers/printers, especially inferred versus explicit `multiplicandAPtxType` and `multiplicandBPtxType` attributes.
- GPU target tests should attach `NVVMTargetAttr` to `gpu.module` operations and confirm `verifyTarget` accepts compatible SM requirements and rejects ops requiring newer SM targets.

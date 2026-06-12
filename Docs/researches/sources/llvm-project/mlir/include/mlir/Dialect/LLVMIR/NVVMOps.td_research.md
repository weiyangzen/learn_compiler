# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMOps.td

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d14dde44b0fc_0001: lines 1-5922
- chunk_fdddbd8b1f4b_0002: lines 5923-6851

## Synthesized Findings

### chunk_d14dde44b0fc_0001 lines 1-5922

# Chunk Research: chunk_d14dde44b0fc_0001

Source: `sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMOps.td`  
Line range: 1-5922

## Scope

This chunk contains the beginning and most of the body of the MLIR NVVM dialect operation TableGen file. It defines common NVVM operation/attribute base classes, NVVM memory-space and memory-order attributes, special-register ops, synchronization/barrier/fence ops, inline PTX support, cp.async and TMA ops, conversion ops, WMMA/MMA/WGMMA op families, cluster launch control ops, dot-accumulate ops, and the beginning of tcgen05 MMA kind attributes. The source file continues beyond this chunk; this report intentionally stops at line 5922.

## APIs And Definitions

The chunk starts by including dialect, enum, type, interface, and trait TableGen dependencies for GPU compilation attributes, LLVM/NVVM dialect base definitions, PTX builder support, memory-space interfaces, integer range inference, type inference, and side-effect interfaces. It then defines pointer type constraints for NVVM address spaces 0, 1, 3, 4, 5, 6, and 7: generic, global, shared, constant, local, tensor, and shared cluster.

Core base APIs are:

- `NVVM_Op`, the dialect-specific op base over `LLVM_OpBase<NVVM_Dialect, ...>`.
- `NVVM_PTXBuilder_Op`, which adds `BasicPtxBuilderOpInterface`.
- `NVVM_Attr`, the dialect-specific attribute base.
- `NVVM_IntrOp`, `NVVM_IntrinsicLoweringOp`, `NVVM_VoidIntrinsicOp`, and `NVVM_SingleResultIntrinsicOp`, which centralize naming and lowering to LLVM/NVVM intrinsics.
- `NVVM_F32UnaryApproxOp`, used by approximate f32 unary math ops with optional `ftz`.

Attribute APIs defined in this chunk include cache eviction priority, memory space, memory scope, shared-space kind, memory order, reduction kind, barrier reduction, proxy kind, shuffle/vote/match kinds, permute modes, cache modifiers, MMA/WGMMA/tcgen05 enum attributes, TMA load/store/reduction modes, CTA group kind, prefetch cache level, cluster launch query type, dot accumulate signedness, and custom structured attributes such as `NVVM_MMAShapeAttr` and `LdStMatrixShapeAttr`.

Special register APIs define pure and range-inferable register reads for lane, warp, SM, grid, thread, block, cluster, shared-memory size, lane masks, clocks, global timer, and envreg registers. Range-aware special-register ops accept an optional `LLVM_ConstantRangeAttr`, implement `InferIntRangeInterface`, import/export LLVM range metadata, and verify the constant range.

Major operation families in this chunk:

- Inline PTX: `nvvm.inline_ptx`, with read-only/read-write/write-only operands, optional predicate, PTX string, PTX builder interface, and `getAsmValues` extension point.
- Approximate math and scalar intrinsics: reciprocal approximation, sin/cos/log2/ex2, rsqrt, nanosleep, performance monitor event.
- Mbarrier and barrier synchronization: init/inval/expect-tx/complete-tx/arrive variants, wait/test/try-wait variants, CTA barrier, barrier arrive, cluster arrive/wait, membar, and fence variants.
- Warp communication: shuffle, vote, warp sync, elect sync, match sync, and permute.
- Async copy: `cp.async.shared.global`, commit/wait, cp.async mbarrier arrive, bulk cp.async commit/wait, global/shared/shared-cluster bulk copies, tensor copies, prefetch, and tensor reduction.
- Conversion ops: TF32, f4/f6/f8 packed conversions, S2F6 conversions, stochastic rounding conversions, and reverse packed-to-fp conversions.
- Matrix ops: WMMA load/store/mma, ldmatrix/stmatrix/movmatrix, `mma.sync`, sparse `mma.sp.sync`, dense/sparse block-scale MMA, WGMMA fence/commit/wait/mma async.
- Control/misc ops: grid dependency control, mapa, bulk shared store, exit, breakpoint.
- tcgen05 ops up to the chunk boundary: tensor memory alloc/dealloc/relinquish/fence/wait/commit/shift, cp, shared-memory descriptor creation, tensor memory load/load-reduce/store, and the beginning of tcgen05 MMA kind attributes.

## Control Flow And Lowering

Most ops encode lowering through TableGen `llvmBuilder` snippets. The dominant pattern is to compute an LLVM intrinsic ID, build translated arguments, and call `createIntrinsicCall`. For simple wrappers, the intrinsic ID is fixed. For configurable ops, helper methods generated or declared in TableGen choose the correct intrinsic based on operands, attributes, address spaces, shapes, or optional flags.

Control decisions are primarily attribute driven:

- Predicated PTX-builder ops such as `mbarrier.init`, `mbarrier.arrive.expect_tx`, TMA tensor copies, and prefetch can choose between intrinsic lowering and inline PTX formatting through `hasIntrinsic()`.
- Fence, memory barrier, proxy, grid dependency, tcgen05 fence/wait/shift, and setmaxregister ops switch over enum attributes to select intrinsic IDs.
- Result-shape-dependent tcgen05 load/store ops compute vector length from the LLVM result or operand type and use `getTcgen05LdIntrinsicID` / `getTcgen05StIntrinsicID`; invalid signatures fatal-error during lowering after verification should have prevented them.
- WMMA/MMA helper TableGen classes synthesize C++ `if` chains mapping `(m,n,k, layout, element type, saturation, sparsity, block-scale format)` to exact LLVM intrinsic enum values.
- Ops returning multi-value LLVM intrinsics, such as elect sync and tcgen05 load-reduce, extract tuple elements with `CreateExtractValue`.

Parsing/printing behavior is mostly declarative through `assemblyFormat`. Some complex matrix ops use custom assembly formats, especially `nvvm.mma.sync`, `nvvm.mma.sp.sync`, and block-scale variants, because they group variadic operands as matrix A/B/C, metadata, selectors, and scale operands.

## State And Invariants

The chunk models many hardware-visible state machines and memory ordering contracts:

- Mbarrier state: current phase, expected arrival count, pending arrival count, and transaction count. Arrive/drop/expect/complete/wait ops mutate or query that state, with scope and relaxed attributes controlling memory synchronization semantics.
- CTA and cluster barrier state: barrier IDs, number of participating threads, reduction predicate/results, and cluster aligned/relaxed behavior.
- Memory ordering state: memory scopes, memory orders, proxy kinds, shared-space qualifiers, and special sync-restrict/proxy rules.
- Async copy state: cp.async groups, cp.async.bulk groups, TMA mbarriers, completion tracking, multicast masks, and L2 cache hints.
- Matrix operation state: matrix shapes, layouts, fragment kinds, accumulator/result types, sparse metadata, ordered metadata, block scale kind, scale vector size, scale format, and operand/result struct types.
- Tensor memory state for tcgen05: allocation/deallocation permissions, tensor memory addresses, CTA groups, async operation commit/wait state, load/store shapes, pack/unpack modes, and shared-memory descriptor bit fields.

Important invariants are expressed through type constraints, traits, optional/default-valued attributes, custom verifiers, and generated helper methods:

- Address-space constraints distinguish generic/global/shared/shared-cluster/tensor pointers and encode undefined behavior when a generic pointer must actually refer to shared/global memory.
- `AttrSizedOperandSegments` is used whenever variadic and optional operands coexist and segment sizes must survive parsing/lowering.
- `AllTypesMatch`, `SameOperandsAndResultType`, `InferTypeOpAdaptor`, and custom predicates enforce result/operand compatibility.
- Many ops have `hasVerifier = 1`, so semantic checks live in generated C++ definitions outside this TableGen chunk.
- Architecture gating uses `NVVMRequiresSM`, `NVVMRequiresSMa`, `NVVMRequiresSMf`, and `NVVMRequiresSMaOrSMf`.

## Dependencies

This chunk depends on definitions from the included TableGen files for:

- `NVVM_Dialect`, enum helpers, memory-space traits, and architecture requirement traits.
- LLVM dialect operation/type bases, pointer type constraints, LLVM constant range attributes, and LLVM module translation support.
- PTX builder interface types, `PtxPredicate`, `PTXRegisterMod`, and `BasicPtxBuilderOpInterface`.
- MLIR attribute constraint utilities such as `ConfinedAttr`, `EnumAttrIsOneOf`, `EnumAttrIsNoneOf`, `IntMinValue`, and `TypeAttrOf`.
- Type and inference interfaces such as `InferIntRangeInterface`, `InferTypeOpAdaptor`, and side-effect interfaces.

Several declared helpers are implemented outside this file, most likely in NVVM dialect C++ sources. Visible examples include `getIntrinsicIDAndArgs` methods for many ops, `getReduxIntrinsicId`, `getMembarIntrinsicID`, `getFenceProxyID`, `getUnidirectionalFenceProxyID`, `getShflIntrinsicId`, `getVoteSyncIntrinsicId`, `getMatchSyncIntrinsicId`, `getStBulkIntrinsicId`, `getLdMatrixIntrinsicId`, `getStMatrixIntrinsicId`, `getTcgen05LdIntrinsicID`, `getTcgen05StIntrinsicID`, range inference helpers, and verifier methods.

The generated lowering snippets also depend on LLVM intrinsic enum names matching TableGen-generated strings. The WMMA/MMA/block-scale mapping classes explicitly state that they mirror `IntrinsicsNVVM.td`, so drift between these two TableGen sources is a key dependency.

## Risks

- This is a large TableGen file with many generated C++ string fragments. Small naming drift between MLIR NVVM op attributes and LLVM intrinsic enum names can silently generate invalid mappings that return `0` or `not_intrinsic` until verification/lowering catches them.
- Several ops mention undefined behavior for mismatched generic address spaces, barrier participation, mbarrier validity, or warp/cluster convergence. The TableGen type system can only partially enforce these constraints.
- Many semantic checks are delegated to external verifiers. This chunk alone does not show exactly which combinations are rejected, so behavior depends on C++ implementations outside the line range.
- Optional predicates create dual lowering paths. Intrinsic and inline PTX paths must stay semantically equivalent for operations such as mbarrier and TMA tensor copies.
- Matrix operation support is encoded through dense TableGen combinatorics. Adding or changing one shape/type/layout requires careful updates across `NVVM_MMA_OPS`, support predicates, intrinsic name builders, verifiers, parsers, and LLVM intrinsic definitions.
- Some architecture requirements look uneven in this chunk, for example only selected cluster special-register ops carry explicit `NVVMRequiresSM<90>` even though nearby cluster registers are related. This may be intentional or covered elsewhere, but it is a cross-check point.
- Fatal errors in tcgen05 load/store lowering for unknown intrinsic signatures indicate verifier coverage is expected to be complete. If verifier logic lags new shapes, invalid IR could reach a fatal lowering path.
- The chunk boundary cuts into `Tcgen05MMAKindAttr`; later collector attributes and tcgen05 MMA op definitions are outside this report. Any interpretation of tcgen05 MMA APIs here is incomplete.

## Unresolved Cross-Chunk References

- Lines after 5922 continue the tcgen05 MMA kind documentation and define collector attributes, tcgen05 MMA ops, SIMT floating arithmetic ops, sqrt ops, tensormap attributes/ops, and target attributes. Those later definitions are not covered here.
- Custom verifier and parser/printer implementations for ops marked `hasVerifier` or `hasCustomAssemblyFormat` are external to this TableGen chunk.
- Helper functions declared in `extraClassDeclaration` and referenced in `llvmBuilder` snippets are not defined here.
- The exact LLVM intrinsic universe is defined in LLVM NVVM intrinsic TableGen files outside this chunk; generated intrinsic IDs here must remain synchronized with that source.
- Documentation references to PTX ISA describe hardware behavior but are not authoritative for verifier coverage in this file.


### chunk_fdddbd8b1f4b_0002 lines 5923-6851

# Chunk Research: chunk_fdddbd8b1f4b_0002

Source path: `sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMOps.td`  
Line range: 5923-6851

## Chunk Overview

This chunk is the final segment of `NVVMOps.td`. It defines a family of MLIR NVVM dialect TableGen records for fifth-generation tensor-core MMA operations, SIMT floating-point arithmetic operations, `sqrt` operations, `tensormap.replace`, and the `#nvvm.target` attribute. The chunk is declarative TableGen, but several records declare generated C++ APIs, custom verifiers, canonicalizers, and LLVM IR builders that are implemented elsewhere in the MLIR NVVM dialect.

The first visible lines continue the `Tcgen05MMAKindAttr` documentation table from a previous chunk, so this range begins inside an existing attribute definition. The file ends at `#endif // NVVMIR_OPS`.

## APIs And TableGen Records

### tcgen05 MMA Attributes And Kind Constraints

- `Tcgen05MMAKindAttr` continues its documented matrix kind table for `i8`, `mxf8f6f4`, `mxf4`, and `mxf4nvf4` and uses assembly syntax `<value>`.
- `Tcgen05MMACollectorOp` is an `I32EnumAttr` with cases `DISCARD`, `LASTUSE`, `FILL`, and `USE`, exposed through `Tcgen05MMACollectorOpAttr` as `#nvvm.tcgen05_mma_collectorop<...>`.
- `Tcgen05MMANonBlockScaleKindAttr` confines `Tcgen05MMAKindAttr` to `f16`, `tf32`, `f8f6f4`, and `i8`.
- `Tcgen05MMABlockScaleKindAttr` confines `Tcgen05MMAKindAttr` to `mxf8f6f4`, `mxf4`, and `mxf4nvf4`.
- `Tcgen05MMABlockScale` is an enum attribute with `DEFAULT`, `BLOCK16`, and `BLOCK32`, exposed through `Tcgen05MMABlockScaleAttr`.
- `Tcgen05MMACollectorBBuffer` is an enum attribute for weight-stationary B collector buffers `B0` through `B3`, exposed through `Tcgen05MMACollectorBBufferAttr`.

### tcgen05 MMA Operations

The chunk defines six fifth-generation tensor core operations, all gated by `NVVMRequiresSMf<[100, 101, 110]>`:

- `NVVM_Tcgen05MMAOp` (`nvvm.tcgen05.mma`) models asynchronous dense MMA. It has `AttrSizedOperandSegments`, a custom verifier, and an LLVM builder that calls `NVVM::Tcgen05MMAOp::getIntrinsicIDAndArgs(...)` before `createIntrinsicCall(...)`.
- `NVVM_Tcgen05MMASparseOp` (`nvvm.tcgen05.mma.sp`) extends dense MMA with `sparseMetadata`. It also uses `AttrSizedOperandSegments`, a custom verifier, and an intrinsic-ID helper.
- `NVVM_Tcgen05MMABlockScaleOp` (`nvvm.tcgen05.mma.block_scale`) models block-scaled MMA with `scaleA` and `scaleB`. It has a custom verifier and intrinsic-ID helper.
- `NVVM_Tcgen05MMASparseBlockScaleOp` (`nvvm.tcgen05.mma.sp.block_scale`) adds `sparseMetadata` to block-scaled MMA. It has a custom verifier and intrinsic-ID helper.
- `NVVM_Tcgen05MMAWsOp` (`nvvm.tcgen05.mma.ws`) models weight-stationary convolution MMA. It has optional `zeroColMask` and an intrinsic-ID helper, but this chunk does not set `hasVerifier`.
- `NVVM_Tcgen05MMAWsSparseOp` (`nvvm.tcgen05.mma.ws.sp`) adds `sparseMetadata` to weight-stationary MMA. It has optional `zeroColMask` and an intrinsic-ID helper, but this chunk does not set `hasVerifier`.

Common operands across these ops include tensor-memory pointers (`LLVM_PointerTensor`) for `matrixD`, optional tensor-pointer or `i64` descriptor forms for `matrixA`, `i64` `matrixB` descriptors, `i32` instruction descriptors (`idesc`), and `i1` `enableInputD`. Dense and sparse non-block-scale ops allow optional `scaleInputD` and optional vector masks of either `vector<4xi32>` or `vector<8xi32>`. Block-scale ops use `scaleA` and `scaleB` tensor pointers instead.

### SIMT Floating-Point Arithmetic

- `SIMTFloatType` accepts scalar `f16`, `bf16`, `f32`, `f64`, and two-lane vectors of those same element types.
- `SaturationModeSatOrNone` restricts saturation to `none` or `sat`.
- `FPArithRoundingMode` restricts rounding to `none`, `rm`, `rn`, `rp`, or `rz`.
- `NVVM_FloatBinaryOp` is a reusable TableGen class for binary floating-point ops. It adds `Pure` and `SameOperandsAndResultType`, accepts `lhs`, `rhs`, defaulted `rnd`, `sat`, and `ftz`, and emits one `SIMTFloatType` result.
- `NVVM_AddFOp` (`nvvm.addf`) is commutative, has a custom verifier, and declares static lowering API `lowerAddFToLLVMIR(...)`.
- `NVVM_SubFOp` (`nvvm.subf`) has a canonicalizer and verifier. Its LLVM builder lowers by creating `fneg(rhs)` and reusing `AddFOp::lowerAddFToLLVMIR(...)`.
- `NVVM_FmaOp` (`nvvm.fma`) is a pure same-type ternary op with explicit `rnd`, defaulted `sat`, `ftz`, `relu`, and `oob` attributes. It declares `lowerFmaToLLVMIR(...)` and calls it from the LLVM builder.

### Sqrt Operations

- `NVVM_SqrtOp` is an `NVVM_SingleResultIntrinsicOp<"sqrt">` with `Pure` and `SameOperandsAndResultType`. It accepts `f32` or `f64`, a confined floating-point rounding mode, defaulted `ftz`, and has a verifier.
- `NVVM_SqrtApproxOp` is an `NVVM_F32UnaryApproxOp<"sqrt.approx">`. Its behavior is documented as a fast approximation with `ftz` handling; inherited details of the base class are outside this range.

### Tensormap Attributes And Operation

The chunk defines the enum vocabulary for `nvvm.tensormap.replace`:

- `TensormapFieldAttr` covers field selectors `global_address`, `rank`, `box_dim`, `global_dim`, `global_stride`, `element_stride`, `elemtype`, `interleave_layout`, `swizzle_mode`, `swizzle_atomicity`, and `fill_mode`.
- `TensormapElemtypeAttr` covers element types from integer widths through `f16`, `f32`, `f64`, `bf16`, `tf32`, `tf32.ftz`, and packed low-bit formats such as `b4x16_p64` and `b6x16_p32`.
- `TensormapInterleaveLayoutAttr`, `TensormapSwizzleModeAttr`, `TensormapSwizzleAtomicityAttr`, and `TensormapFillModeAttr` define the attribute-only replacement domains.
- `TensormapFieldValueAttr` is an `AnyAttrOf` union over the attribute-valued field domains.
- `NVVM_TensormapReplaceOp` (`nvvm.tensormap.replace`) is a void intrinsic op gated by `NVVMRequiresSMaOrSMf<[90, 103], [100, 101, 110, 120]>`. It has a verifier, accepts a tensor-map address in global or shared memory, either an optional integer `new_value` or optional `new_value_attr`, and an optional `ord` confined to integer values 1 through 5.

### Target Attribute

`NVVM_TargetAttr` defines the `#nvvm.target` GPU target attribute and declares `GPUTargetAttrVerifyInterface` methods. It carries:

- Optimization level `O`, default `2`.
- Target triple, default `nvptx64-nvidia-cuda`.
- Target chip, default `sm_75`.
- Target features string, default empty.
- Optional target flags dictionary.
- Optional link file array.
- `verifyTarget`, default `true`, controlling SM version checks on ops.

It uses optional struct assembly, skips default builders, generates a verifier declaration, and supplies helper APIs `hasFlag`, `hasFastMath`, `hasFtz`, `hasCmdOptions`, `getCmdOptions`, and `verifyTarget`. The inline helper definitions inspect the `flags` dictionary for `fast`, `ftz`, and `ptxas-cmd-options`.

## Control Flow And Lowering

Most of this chunk is declarative operation schema, but several records define generated lowering control flow:

1. Each `tcgen05.mma*` op LLVM builder asks a static `getIntrinsicIDAndArgs(Operation &, LLVM::ModuleTranslation &, llvm::IRBuilderBase &)` helper for an LLVM intrinsic ID and argument list.
2. The builder then emits the intrinsic through `createIntrinsicCall(builder, ID, args)`.
3. `nvvm.addf` delegates lowering to `NVVM::AddFOp::lowerAddFToLLVMIR(...)`.
4. `nvvm.subf` creates an LLVM `fneg` of the RHS and then delegates to the same add lowering helper, so subtraction lowering is intentionally expressed as add-with-negated-RHS.
5. `nvvm.fma` delegates all LLVM IR emission to `NVVM::FmaOp::lowerFmaToLLVMIR(...)`.
6. `nvvm.sqrt` and `nvvm.tensormap.replace` inherit intrinsic-lowering behavior from their base classes, with custom verification enabled in this chunk.
7. `NVVM_TargetAttr` inline helper methods perform simple dictionary lookups; its declared `verifyTarget(Operation *gpuModule)` is external to the chunk.

There is no imperative parser or verifier body in this range, only TableGen declarations that generate C++ classes and dispatch into external implementations.

## State And Data Model

The state represented here is the schema state for the NVVM dialect:

- Attribute state includes enum numeric values and mnemonic spellings. These values become part of generated C++ enums and textual MLIR assembly.
- Operand/result state defines MLIR operation interfaces for tensor-core MMA, arithmetic, square root, and tensormap mutation.
- Default attribute state is significant: collector ops default to `DISCARD`, weight-stationary B buffer defaults to `B0`, block scale defaults to `DEFAULT`, arithmetic `sat` defaults to `NONE`, `ftz` defaults to `false`, and `#nvvm.target` parameters decay to CUDA/NVPTX defaults.
- Architecture-gating traits encode target availability for tcgen05, tensormap, and target verification workflows.
- `NVVM_TargetAttr` carries compilation configuration state for GPU modules, including flags that later code can query for fast math, FTZ, and ptxas command options.

The chunk does not define mutable runtime state. Operations such as `tcgen05.mma*` and `tensormap.replace` model side effects at the target instruction level, but their memory effects or side-effect interfaces are inherited or implemented outside this line range.

## Dependencies

This chunk depends on earlier definitions in the same TableGen file and adjacent MLIR/LLVM infrastructure:

- `NVVM_Op`, `NVVM_VoidIntrinsicOp`, `NVVM_SingleResultIntrinsicOp`, `NVVM_F32UnaryApproxOp`, and `NVVM_Attr` base classes are defined earlier.
- Type constraints such as `LLVM_PointerTensor`, `LLVM_PointerGlobal`, `LLVM_PointerShared`, `I1`, `I32`, `I64`, `F16`, `BF16`, `F32`, `F64`, `VectorOfLengthAndType`, and `FixedVectorOfLengthAndType` are imported or defined outside this chunk.
- `Tcgen05MMAKind*` enum cases and `CTAGroupKindAttr` are defined before this range.
- `SaturationModeAttr`, `SaturationModeNone`, `SaturationModeSat`, `FPRoundingModeAttr`, and the individual rounding enum cases are defined before this range.
- Architecture traits `NVVMRequiresSMf` and `NVVMRequiresSMaOrSMf`, intrinsic helpers such as `createIntrinsicCall`, and translation types `LLVM::ModuleTranslation` and `llvm::IRBuilderBase` are external to this chunk.
- Custom verifiers, canonicalizers, target verification, and most intrinsic-selection helpers are declared here but implemented in generated or C++ source files outside this TableGen slice.

## Risks And Edge Cases

- The chunk starts inside the `Tcgen05MMAKindAttr` description, so a chunk-local reader misses the enum case definitions and the first part of the supported-kind table.
- Several textual descriptions contain small inconsistencies or likely typos, such as stray backticks in tcgen05 block-scale and weight-stationary formulas, and `tcgen05.mma.sp.block_scale` saying one branch applies "if `enableInputD` is specified" while other ops use `enableInputD` false/otherwise wording.
- The optional `disableOutputLane` mask accepts two vector lengths; the description ties length to `ctaGroup`, but the declarative type constraint alone does not enforce that mapping. The custom verifier must do so.
- `scaleInputD` is documented as an immediate with valid range `[0, 15]`, but the TableGen type is only `Optional<I64>`. Range/immediacy enforcement must be in the verifier or lowering.
- `matrixA` can be either a tensor pointer or an `i64` descriptor. The legality of `aShift`, sparse metadata, and descriptor forms depends on verifier/lowering logic not visible here.
- Weight-stationary tcgen05 ops declare no `hasVerifier` in this chunk, unlike the dense and block-scale variants. If verifier logic exists elsewhere, it is not connected visibly here; if it does not, constraints such as `zeroColMask` and kind legality may rely only on types and lowering failures.
- `TensormapReplaceOp` allows both `new_value` and `new_value_attr` to be optional at the declarative level. The verifier must enforce exactly the valid replacement form for each field.
- `TensormapReplaceOp` confines `ord` to 1 through 5, but the description says it is required only for dimension/stride fields. Field-specific ord presence and integer width checks are not expressible in this record alone.
- `NVVM_TargetAttr::getCmdOptions()` calls `getFlags().getNamed("ptxas-cmd-options")` without the null guard used by `hasFlag`. Callers should avoid invoking it unless `hasCmdOptions()` is true or the generated optional/dictionary accessor is known to tolerate absence.
- Enum numeric values and mnemonic strings are ABI/textual-IR sensitive. Reordering or renaming any enum case would affect generated C++ APIs and MLIR assembly compatibility.

## Unresolved Cross-Chunk References

- Full `Tcgen05MMAKind` case definitions and the beginning of `Tcgen05MMAKindAttr` are before line 5923.
- The `tcgen05.mma_smem_desc` op referenced by multiple descriptions is defined earlier in this file, outside this chunk.
- `CTAGroupKindAttr`, target architecture traits, NVVM base op classes, and pointer address-space aliases are defined before this line range.
- Implementations for `getIntrinsicIDAndArgs`, `lowerAddFToLLVMIR`, `lowerFmaToLLVMIR`, operation verifiers, `SubFOp` canonicalization, and `NVVM_TargetAttr::verifyTarget` are not in this chunk.
- The exact LLVM intrinsics selected for tcgen05 MMA, arithmetic, sqrt, and tensormap operations must be resolved from the corresponding MLIR NVVM C++ lowering files and generated intrinsic definitions.


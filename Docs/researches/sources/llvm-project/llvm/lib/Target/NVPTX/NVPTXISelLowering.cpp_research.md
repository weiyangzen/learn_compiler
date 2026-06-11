# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp/chunk-4fb8affd2b98-00001-of-00002_research.md` |
| 2 | 262144-303235 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp/chunk-4fb8affd2b98-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4fb8affd2b98-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp`

**Purpose:** This chunk implements much of NVPTX SelectionDAG lowering: target legality setup, call/return ABI lowering, parameter marshalling, stack/varargs handling, vector load/store lowering, selected NVVM intrinsic lowering, inline asm constraints, and many NVPTX-specific DAG combines. It bridges LLVM IR/SelectionDAG operations to NVPTX target nodes such as `NVPTXISD::CALL`, `LoadV*`, `StoreV*`, `PRMT`, `BFI`, `FMAXNUM3`, `TCGEN05_*`, and stack/param-space nodes.

**Important configuration and controls:** Command-line options in this chunk include `nvptx-sched4reg`, `nvptx-fma-level`, `nvptx-prec-divf32`, `nvptx-prec-sqrtf32`, and `nvptx-approx-log2f32`. These affect scheduling preference, FMA contraction, f32 division/sqrt precision, FTZ behavior, and approximate `log2`. Subtarget feature checks are pervasive: PTX/SM gates control FP16/BF16/f32x2, 256-bit vector load/store, `brx`, dynamic stack allocation, tensor-map replacement modes, tcgen05 forms, min/max3, atomics, and inline asm `q` 128-bit operands.

**Key symbols and helpers:** `NVPTXTargetLowering::NVPTXTargetLowering` is the central legality table, registering NVPTX register classes and setting `Legal`, `Custom`, `Expand`, or `Promote` actions for integer, floating, vector, atomic, vararg, stack, intrinsic, and packed-vector operations. ABI helpers include `ComputePTXValueVTs`, `promoteScalarIntegerPTX`, `VectorizePTXValueVTs`, `correctParamType`, `getPrototype`, `getArgumentAlignment`, `getParamSymbol`, and `getCallParamSymbol`. Vector/memory helpers include `IsPTXVectorType`, `getVectorLoweringShape`, `replaceLoadVector`, `lowerSTOREVector`, `lowerMLOAD`, `lowerMSTORE`, and packed-vector builders/extractors. Intrinsic dispatch helpers include `lowerIntrinsicVoid`, `lowerIntrinsicWChain`, `lowerIntrinsicWOChain`, `lowerTcgen05Ld`, `lowerTcgen05LdRed`, `lowerTcgen05St`, `LowerTcgen05MMADisableOutputLane`, `lowerPrmtIntrinsic`, and `lowerCvtRSIntrinsics`.

**Call/ABI integration:** `LowerCall`, `LowerFormalArguments`, and `LowerReturn` implement PTX parameter-space calling conventions. They create `.param` declarations, scalar or byte-array parameters, indirect-call prototypes, vararg unsized arrays, ABI-required scalar promotion to at least 32 bits, byval copying, return-value param slots, and vectorized param load/store when alignment and contiguity allow. `LowerCall` also marks external-symbol libcalls with `"nvptx-libcall-callee"` and diagnoses unknown intrinsics that reach the backend.

**Operation lowering:** `LowerOperation` dispatches many custom cases: address-space casts, packed-vector `BUILD_VECTOR`/`EXTRACT_VECTOR_ELT`/`INSERT_VECTOR_ELT`/`VECTOR_SHUFFLE`, vector reductions, loads/stores, masked memory, shifts, `SELECT i1`, `FROUND`, `FCOPYSIGN`, BF16 conversion workarounds, varargs, 64-bit funnel shifts/rotates, dynamic stack ops, 128-bit register copies, `FREM`, `BSWAP`, and intrinsic lowering. Stack save/restore/dynamic alloca are gated on PTX >= 7.3 and sm >= 52, otherwise diagnostics are emitted and fallback values are returned.

**Dependencies:** This code depends heavily on LLVM CodeGen SelectionDAG APIs, `TargetLowering`, `MachineFunction`, `MachineMemOperand`, `DataLayout`, IR type/attribute APIs, NVPTX target headers, NVVM intrinsic IDs, NVPTX address-space constants, subtarget feature queries, and target-specific `NVPTXISD` node definitions. It assumes corresponding TableGen instruction patterns and AsmPrinter support for emitted target nodes and call prototypes.

**DAG combine role:** The chunk defines NVPTX-specific combines for FMA formation, integer MAD-like patterns, `mul.wide`, vector unpack/load and pack/store fusion, packed extraction, f16/bf16 vector setcc, min/max3 formation, scalarizing problematic `v2f32` ops, and remainder simplification. These are performance-sensitive and often gated by optimization level, legality stage, subtarget features, use counts, and register-pressure heuristics.

**Risks and sharp edges:** Several paths encode ABI and PTX ISA assumptions directly: i8/i1 storage promotion, scalar returns promoted to 32 bits, param alignment, vararg layout, `retval0`/`func_retval0` symbols, indirect-call prototype string construction, and address-space refinement. Comments call out known fragility around LDU lowering, vector element sizes not byte-multiple in `ComputePTXValueVTs`, and generic unaligned vector extload/truncstore expansion. Many intrinsic switch tables are large and brittle; missing a new NVVM intrinsic or wrong `memVT`/alignment can silently mis-model memory effects or select invalid PTX. Feature gates must stay aligned with PTX ISA support, especially for BF16, tcgen05, tensor-map, dynamic stack, 256-bit vector memory, and SM100 min/max3.

**Study notes:** Read this file as the NVPTX backend’s ABI and legality contract for SelectionDAG. The constructor explains what the backend wants the legalizer to leave alone, expand, promote, or route back to custom lowering. The call/return routines show how LLVM values become PTX `.param` memory. The vector load/store lowering shows how LLVM vectors are reshaped into PTX vector instructions or packed registers. The intrinsic sections are the map from NVVM IR surface area to backend target nodes. This chunk ends mid-`PerformSELECTShiftCombine`, so later select-shift combine logic and any remaining file behavior are not visible here.

### Chunk 2: `chunk-4fb8affd2b98-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp`

Partial chunk covering NVPTX SelectionDAG combines, custom legalization, atomics policy, object-file hooks, and target known-bits/demanded-bits handling.

**Purpose:** Implements NVPTX-specific lowering refinements after generic SelectionDAG formation. The code recognizes target-friendly idioms, rewrites generic DAG nodes into NVPTXISD nodes, handles custom result legalization for unsupported types/intrinsics, and encodes target ABI behavior for atomics and PTX data movement instructions.

**Important symbols and behavior:**

- `PerformSELECTShiftCombine` recognizes guarded logical shifts such as `shift_amt > bitwidth-1 ? 0 : shift` and converts them to `NVPTXISD::SRL_CLAMP` / `SHL_CLAMP`, matching PTX shift semantics.
- `PerformVSELECTCombine` special-cases `v4i8` `VSELECT` by scalarizing lanes and doing select work in `i32`, avoiding extra i8/i16 conversions.
- `PerformBUILD_VECTORCombine` optimizes packed 2-element 16-bit vectors into a `PRMT` byte permutation when operands are truncations from `i32`, optionally folding `srl x, 16`.
- `combineADDRSPACECAST` removes inverse addrspace casts.
- `getPRMTSelector`, `computePRMT`, `combinePRMT` implement PRMT selector normalization and constant folding for `NVPTXISD::PRMT`.
- `sinkProxyReg` / `combineProxyReg` push simple operations through `NVPTXISD::ProxyReg` so the proxy wraps loads directly, improving later combines around call-return materialization.
- `combineF16AddWithNeg` rewrites NVVM saturated f16/v2f16 add-with-neg into target subtract nodes using `getF16SubOpc`.
- `NVPTXTargetLowering::PerformDAGCombine` is the central dispatch for visible combines: arithmetic, loads/stores, shifts, min/max, PRMT, ProxyReg, SETCC, SELECT/VSELECT, and intrinsic-without-chain handling.
- `ReplaceBITCAST` custom-lowers bitcast-to-`v2i8` via `i16` unpacking rather than stack-based promotion.
- `ReplaceINTRINSIC_W_CHAIN` custom-lowers NVVM LDU/LDG vector and i8 forms, plus many `tcgen05` load and load-reduction intrinsics through helper calls visible only by name.
- `ReplaceCopyFromReg_128`, `replaceAtomicSwap128`, and `replaceProxyReg` handle custom result legalization for `i128`, proxy register typing, and 128-bit atomics.
- `shouldExpandAtomicRMWInIR`, `shouldInsertFencesForAtomic`, `atomicOperationOrderAfterFenceSplit`, `emitLeadingFence`, and `emitTrailingFence` encode NVPTX atomic expansion/fence policy based on type width, operation, PTX version, SM version, and memory ordering.
- `getPreferredFPToIntOpcode` prefers unsigned FP-to-int conversion unless unsigned is not legal and signed is legal.
- `NVPTXTargetObjectFile::SelectSectionForGlobal` routes globals to the data section.
- `computeKnownBitsForPRMT`, `computeKnownBitsForLoadV`, `computeKnownBitsForTargetNode`, and `SimplifyDemandedBitsForTargetNode` provide target-aware known-bits and demanded-bits simplification, especially for `PRMT`.

**Dependencies and integration points:**

Uses LLVM SelectionDAG APIs (`SDNode`, `SDValue`, `SelectionDAG`, `DAGCombinerInfo`, `TargetLoweringOpt`), LLVM IR atomic classes, `KnownBits`, `APInt`, NVPTX target nodes (`NVPTXISD::*`), NVVM intrinsic IDs, and subtarget feature queries through `STI`. It depends on helper functions/types not shown here, including `getPRMT`, `lowerTcgen05Ld`, `lowerTcgen05LdRed`, `replaceLoadVector`, `combineLOAD`, `combineSTORE`, and several arithmetic combine helpers.

**Risks and correctness sensitivities:**

- PRMT logic is byte-selector-sensitive; selector normalization, sign-extension bit handling, and demanded-bits mapping must stay aligned with PTX ISA semantics.
- `PerformBUILD_VECTORCombine` avoids multi-use truncates to reduce register-pressure regressions; changing this could trade instruction count for worse occupancy/register use.
- Atomic expansion depends tightly on PTX/SM feature gates. Incorrect `STI` checks could emit unsupported atomics or unnecessarily expand native ones.
- Fence splitting is ABI-sensitive for `seq_cst` and CAS-loop emulation; changes risk memory-ordering bugs.
- Custom legalization paths assume specific result layouts and operand conventions, especially for `i128`, vector LDU/LDG, and `tcgen05` intrinsics.

**Study notes:**

This chunk is best read as the late target-specific cleanup layer for NVPTX lowering. The main themes are avoiding inefficient generic legalization, exposing PTX-native operations such as PRMT and clamped shifts, and preserving ABI-correct behavior for calls and atomics. For deeper study, trace each `NVPTXISD::*` node from creation here to instruction selection patterns and PTX emission.

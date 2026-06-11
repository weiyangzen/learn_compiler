# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp/chunk-6a33c8fcfe4e-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp/chunk-6a33c8fcfe4e-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp/chunk-6a33c8fcfe4e-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp/chunk-6a33c8fcfe4e-00004-of-00005_research.md` |
| 5 | 1048576-1071919 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp/chunk-6a33c8fcfe4e-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6a33c8fcfe4e-00001-of-00005`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

- **Purpose:** This chunk is the core of RISC-V SelectionDAG lowering setup. The visible portion is dominated by `RISCVTargetLowering` initialization and helper routines that define register classes, legal/custom/expand actions, calling-convention behavior, memory-intrinsic metadata, RVV/fixed-vector bridging, cost modeling, and custom lowering for FP/vector/build-vector/shuffle cases.

- **Important symbols/configuration:** `RISCVTargetLowering::RISCVTargetLowering` is the central policy table builder. It configures behavior from `RISCVSubtarget` feature bits such as `hasVInstructions*`, `hasStdExtP`, `hasStdExtZfa`, `hasStdExtZbb/Zvbb/Zvkb`, `hasStdExtZfh*`, `hasStdExtZfbfmin`, vendor extensions, ABI mode, and RV32/RV64. File-scope knobs include `ExtensionMaxWebSize`, `AllowSplatInVW_W`, `NumRepeatedDivisors`, `FPImmCost`, and `ReassocShlAddiAdd`; `NumTailCalls` is tracked as a statistic. Helper clusters in this chunk include RVV register/LMUL utilities (`getLMUL`, `getRegClassIDForLMUL`, `getRegClassIDForVecVT`, `getContainerForFixedLengthVector`), legality queries (`isLegalAddressingMode`, `isTruncateFree`, `isFPImmLegal`, `shouldExpandGetVectorLength`), intrinsic memory classification (`getTgtMemIntrinsic`), FP lowering (`lowerINT_TO_FP`, `lowerFP_TO_INT*`, `lowerVectorFTRUNC_*`), and aggressive vector construction/shuffle lowering (`lowerBUILD_VECTOR`, `lowerBuildVectorViaVID`, `lowerBuildVectorViaDominantValues`, `lowerVECTOR_SHUFFLE`, `lowerVECTOR_SHUFFLEAsVSlide1/VSlidedown/Rotate`, `lowerShuffleViaVRegSplitting`).

- **Dependencies:** This code sits on LLVM CodeGen DAG infrastructure (`SelectionDAG`, `SDValue`, `ISD`, `MachineMemOperand`, `TargetLowering`) and RISC-V target-specific components (`RISCVSubtarget`, `RISCVRegisterInfo`, `RISCVISD`, `RISCVVIntrinsicsTable`, `RISCVMatInt`, ABI/register-class enums). It also depends on LLVM IR/intrinsics typing, APInt/APFloat utilities, and RVV type modeling (`MVT`, scalable/fixed vectors, tuple types).

- **Integration role:** The constructor establishes what the rest of the backend may emit for scalar, FP, packed-SIMD (`P`), and RVV codegen. Later legalization, DAG combine, instruction selection, and intrinsic lowering all rely on these tables and helpers. The intrinsic memory descriptors in `getTgtMemIntrinsic` are especially important for aliasing/ordering correctness of RVV loads/stores and masked atomics. The fixed-length-vector helpers show how LLVM reuses RVV containers even when the IR type is fixed-length.

- **Risks / delicate areas:** This file is highly feature-combinatorial; many branches are conditioned on subtle extension interactions, ABI fallbacks, and RV32-vs-RV64 legality. Several comments mark known limitations: incomplete VLEN=32 support, partial fixed-length RVV support, conservative shuffle/build-vector lowering, promotion-based handling for `f16`/`bf16`, and cost heuristics that are explicitly approximate. There are multiple places where legality and profitability are intertwined; regressions here can easily appear as miscompiles, infinite legalization/combine loops, or severe code-size/perf changes. The visible `lowerVECTOR_SHUFFLE` implementation is truncated mid-function, so conclusions about its full lowering strategy should be treated as partial.

- **Study notes:** Read this file as a policy layer first, not as one algorithm. Start with the constructor to map feature flags to legal/custom/expand decisions. Then follow the helper families separately: scalar legality, RVV container/subregister math, FP conversion/rounding lowering, build-vector formation, and shuffle decomposition. The repeated pattern is “convert fixed vectors to scalable RVV container, operate with mask/VL, then convert back”; understanding `getDefaultVLOps`, `convertToScalableVector`, and `convertFromScalableVector` makes much of the vector code easier to follow.

### Chunk 2: `chunk-6a33c8fcfe4e-00002-of-00005`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

**Purpose**

This chunk is a large middle section of RISC-V SelectionDAG lowering. It translates LLVM generic DAG operations, vector shuffles, vector memory ops, scalar/vector FP/integer conversions, TLS/global addressing, intrinsics, reductions, selects, and subvector operations into RISC-V-specific `RISCVISD::*` nodes or legal fallback DAG shapes.

The visible code is especially RVV-heavy: it lowers fixed-length vectors through scalable container vectors, manages VL/mask operands, chooses specialized shuffle forms, and handles target-extension-specific paths for Zvbb/Zvbc/Zvzip/Zvabd/Zicond/Zfa/P/XAndes/XRivos/VCIX and others.

**Important Symbols And Behavior**

- `lowerVECTOR_SHUFFLE(...)` visible tail:
  - Recognizes deinterleave/interleave, slide-pair, rotate, spread, compress, and gather-like shuffles.
  - Uses specialized nodes such as `RI_VUNZIP2A_VL`, `RI_VZIP2A_VL`, `VPAIRE_VL`, `VPAIRO_VL`, `VRGATHER_VV_VL`, `VRGATHEREI16_VV_VL`, `VECTOR_COMPRESS`, `VSELECT`.
  - Contains several LMUL/VLEN heuristics to avoid expensive high-LMUL gathers.

- `isShuffleMaskLegal(...)`:
  - Allows splats broadly, rejects `i1` vectors, and allows reverse masks, element rotates via masked slide pairs, and interleave masks.

- Count/bit operations:
  - `lowerCTLZ_CTTZ_ZERO_POISON` lowers leading/trailing zero counts through FP conversion and exponent extraction when vector bit-count instructions are unavailable.
  - `lowerVPCttzElements` and `lowerCttzElts` use `VFIRST_VL`, with non-zero-poison forms mapping `-1` to VL.

- Unaligned vector memory:
  - `expandUnalignedRVVLoad/Store` re-express unaligned vector memory as equivalent byte-vector loads/stores.
  - `expandUnalignedVPLoad/VPStore` do similar for VP memory ops, but only for all-ones masks; masked unaligned VP memory is explicitly a FIXME.

- Constants and FP constants:
  - `lowerConstant` chooses between inline materialization and constant-pool lowering based on `useConstantPoolForLargeInts`, materialization cost, opt-size, and two-register sequences.
  - `lowerConstantFP` lowers legal Zfa floating immediates through `RISCVISD::FLI`, optionally followed by `FNEG`.

- Scalar control/memory:
  - `LowerPREFETCH` drops unsupported instruction-prefetch for `XMIPSCBOP`.
  - `LowerATOMIC_FENCE` simplifies fences for `Ztso` and single-thread fences to `MEMBARRIER`.

- FP classification/min/max/sign ops:
  - `LowerIS_FPCLASS` maps LLVM `IS_FPCLASS` masks to RISC-V `FCLASS`/`FCLASS_VL`.
  - `lowerFMAXIMUM_FMINIMUM` preserves NaN-propagating semantics by merging NaN operands before using RISC-V min/max.
  - `lowerFABSorFNEG` and `lowerFCOPYSIGN` implement `f16`/`bf16` sign manipulation via integer moves and masks.

- Main dispatcher:
  - `RISCVTargetLowering::LowerOperation` is the central integration point.
  - It dispatches many `ISD::*` operations to helper lowerings, including vectors, FP conversions, reductions, intrinsics, TLS/global addresses, loads/stores, selects, shifts, trampoline/cache ops, VP operations, and partial dot-product reductions.

- Vector conversion/splitting helpers:
  - `isPromotedOpNeedingSplit`, `SplitVectorOp`, `SplitVectorReductionOp`, and `SplitStrictFPVectorOp` handle cases where promoted `f16`/`bf16` vectors need splitting because equivalent `f32` vector types are illegal.
  - `lowerVectorFPExtendOrRound` and `lowerStrictFPExtendOrRoundLike` handle RVV’s limited one-step widening/narrowing rules, using `f32` intermediates and round-to-odd for double-rounding cases.

- Address lowering:
  - `getAddr` selects PIC/GOT, small/medium/large code model sequences, external weak handling, tagged-global constraints, and vendor `QC_E_LI`.
  - TLS helpers cover LocalExec, InitialExec, General/Local Dynamic, TLSDESC, and emulated TLS fallback.

- Select and branch lowering:
  - `lowerSelectToBinOp` rewrites selects into bitwise/arithmetic idioms when profitable.
  - `lowerSELECT` handles packed P-extension vectors through integer bitcasts, vector selects through splatted masks, Zicond/CZERO lowering, FP-in-GPR selection for Zfinx, and branch-based `SELECT_CC`.
  - `lowerBRCOND` folds integer `SETCC` into `BR_CC`.

- Intrinsic lowering:
  - `LowerINTRINSIC_WO_CHAIN`, `LowerINTRINSIC_W_CHAIN`, and `LowerINTRINSIC_VOID` map many RISC-V intrinsics to custom DAG nodes.
  - Visible intrinsic classes include scalar crypto/bitmanip, tuple insert/extract, thread pointer, vector moves, fixed-vector segment load/store wrappers, vector crypto EGW validation, VCIX processing, and scalar operand promotion.

- Reductions:
  - `getRVVReductionOp`, `lowerVectorMaskVecReduction`, `lowerVECREDUCE`, `lowerFPVECREDUCE`, and `lowerVPREDUCE` lower integer, mask, FP, and VP reductions to RVV reduction nodes.
  - FP maximum/minimum variants explicitly handle NaN propagation when required.

- Vector element/subvector operations:
  - `lowerINSERT_VECTOR_ELT` and `lowerEXTRACT_VECTOR_ELT` use RVV slide/move patterns, with special paths for `i1`, `f16`/`bf16`, RV32 `i64`, exact VLEN, and P-extension packed vectors.
  - `lowerINSERT_SUBVECTOR` handles mask bitcasts, fixed-length-to-scalable conversions, exact VLEN subregister decomposition, and slide-up fallback.
  - `lowerEXTRACT_SUBVECTOR` begins in this chunk and mirrors mask/vector-register concerns, but the chunk ends mid-function.

**Dependencies And Configuration Inputs**

- Heavy dependency on LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDLoc`, `MVT`, `EVT`, `SDNodeFlags`, `MachineMemOperand`, `MachinePointerInfo`.
- Target feature gates are central:
  - RVV: `hasVInstructions`, `getRealMinVLen`, `getRealVLen`, `getELen`.
  - Vector extensions: `Zvbb`, `Zvbc`, `Zvabd`, `Zvzip`, crypto vector extensions.
  - Scalar extensions/vendors: `Zfa`, `Ztso`, `Zicond`, `Zfinx`, `P`, `XAndesBFHCvt`, `XRivosVizip`, `XMIPSCBOP`, `Xqcili`, VCIX.
- ABI/codegen dependencies include code model, PIC mode, TLS model, soft/hard float ABI, endianness, RV32/RV64, tagged globals, and Linux `clear_cache`.

**Integration Role**

This code sits between target-independent LLVM DAG legalization and RISC-V instruction selection. It creates target-specific DAG nodes that later TableGen patterns, pseudo expansion, register allocation, and post-isel combines can turn into concrete RISC-V instructions. For RVV fixed-length vectors, it repeatedly converts to scalable container types, attaches VL/mask operands, then converts results back.

**Risks And Sharp Edges**

- Many paths rely on exact feature predicates; incorrect subtarget gating can produce illegal nodes or miss better instructions.
- Fixed-length vector lowering is sensitive to VLEN knowledge. Unknown VLEN often forces slide-based code instead of subregister manipulation.
- Shuffle lowering has substantial heuristic complexity; performance regressions are plausible around high LMUL, gather cost, and mask widening.
- Unaligned VP load/store only supports all-ones masks; real masked unaligned accesses fall back.
- Several paths use `assert`/`llvm_unreachable` for assumptions about types, element sizes, or intrinsic forms.
- NaN behavior is carefully preserved for `fmaximum/fminimum` and FP reductions; changing these paths risks semantic bugs.
- Trampoline generation encodes real instructions and offsets manually, so branch protection layout and cache-flush ranges are ABI-sensitive.

**Study Notes**

Read this chunk as a catalog of RISC-V lowering policy rather than isolated helpers. The recurring pattern is: check legality/features, convert fixed vectors to scalable containers, compute default mask/VL, emit a `RISCVISD::*_VL` node, then convert back if needed. The most important mental models are RVV LMUL/VLEN constraints, mask type handling, and when lowering chooses subregister operations versus slides/gathers.

### Chunk 3: `chunk-6a33c8fcfe4e-00003-of-00005`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

Partial chunk of RISC-V SelectionDAG lowering and DAG-combine logic, heavily focused on RVV vector lowering, fixed-length-to-scalable vector adaptation, memory intrinsics, FP environment lowering, custom type legalization, and RISC-V-specific DAG optimizations.

**Purpose**

This code lowers generic LLVM SelectionDAG operations into RISC-V-specific `RISCVISD::*` nodes and RISC-V intrinsics. The visible chunk covers:

- RVV vector interleave/deinterleave/reverse/splice/compress.
- Fixed-length vector load/store lowering through scalable RVV containers.
- Masked, VP, strided, gather, scatter, fault-first loads.
- Floating-point CSR environment operations.
- Custom legalization for RV32/RV64 scalar integer, FP, vector, and intrinsic edge cases.
- DAG combines for arithmetic, bit operations, reductions, vector widening, vendor extensions, and memory-pair formation.

**Important Symbols And Configuration**

Key lowering entry points visible:

- `lowerVECTOR_DEINTERLEAVE`, `lowerVECTOR_INTERLEAVE`
- `lowerSTEP_VECTOR`, `lowerVECTOR_REVERSE`, `lowerVECTOR_SPLICE`
- `lowerFixedLengthVectorLoadToRVV`, `lowerFixedLengthVectorStoreToRVV`
- `lowerMaskedLoad`, `lowerMaskedStore`, `lowerLoadFF`
- `lowerVectorCompress`
- `lowerVectorStrictFSetcc`
- `lowerABS`, `lowerToScalableOp`, `lowerVPOp`
- `lowerVPMergeMask`, `lowerVPSpliceExperimental`, `lowerVPReverseExperimental`
- `lowerVPStridedLoad`, `lowerVPStridedStore`
- `lowerMaskedGather`, `lowerMaskedScatter`
- FP CSR/environment lowering: `lowerGET_ROUNDING`, `lowerSET_ROUNDING`, `lowerGET_FPENV`, `lowerSET_FPENV`, `lowerRESET_FPENV`, `lowerGET_FPMODE`, `lowerSET_FPMODE`, `lowerRESET_FPMODE`
- Custom type legalization: `RISCVTargetLowering::ReplaceNodeResults`

Important helper/combine symbols:

- `widenVectorOpsToi8`
- `getRISCVWOpcode`, `customLegalizeToWOp`, `customLegalizeToWOpWithSExt`
- Reduction combines: `getVecReduceOpcode`, `combineBinOpOfExtractToReduceTree`, `combineBinOpToReduce`
- Scalar arithmetic combines: `transformAddShlImm`, `combineShlAddIAdd`, `transformAddImmMulImm`
- Boolean/select combines: `combineSelectAndUse`, `combineDeMorganOfBoolean`, `combineAddOfBooleanXor`, `combineSubOfBoolean`
- Vector narrowing/widening combines: `combineBinOpOfZExt`, `combineTruncSelectToSMaxUSat`, `combinePExtTruncate`
- RVV widening framework: `NodeExtensionHelper`, `CombineResult`, `combineOp_VLToVWOp_VL`
- Vendor-specific combines: XTHead memory pair, Xqcibm bitfield insert, XRivos Vizip, Zvzip, Zvabd, Zicond-like `CZERO`.

Configuration and feature gates are mostly through `Subtarget`, including:

- Standard/vector extensions: `hasVInstructions`, `hasStdExtZvzip`, `hasStdExtZvabd`, `hasStdExtZvbb`, `hasStdExtZbb`, `hasStdExtZbs`, `hasStdExtZbkb`, `hasStdExtZfh`, `hasStdExtZfhOrZhinx`, `hasStdExtZfbfmin`, `hasStdExtP`, `hasStdExtM`, `hasStdExtZmmul`
- Vendor extensions: `hasVendorXRivosVizip`, `hasVendorXTHeadMemPair`, `hasVendorXTHeadBb`, `hasVendorXqcibm`, `hasVendorXqciac`
- Architecture state: `is64Bit`, `getXLenVT`, `getELen`, `getRealMaxVLen`, `getRealMinVLen`, `getMaxLMULForFixedLengthVectors`, endianness.

**Dependencies**

This code depends on LLVM SelectionDAG infrastructure:

- `SelectionDAG`, `SDValue`, `SDNode`, `SDLoc`, `SDVTList`, `EVT`, `MVT`
- DAG node families: `ISD::*`, `RISCVISD::*`
- VP/masked node types: `VPLoadSDNode`, `VPStoreSDNode`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, `VPGatherSDNode`, `VPScatterSDNode`
- Memory and frame machinery: `MachineFunction`, `MachineMemOperand`, `MachinePointerInfo`, fixed stack objects
- RISC-V target support: `RISCVSubtarget`, `RISCVVType`, `RISCVTargetLowering`, `RISCVSelectionDAGInfo`, `RISCVSysReg`, `RISCVFPRndMode`, `RISCVExceptFlags`
- LLVM utilities: `SmallVector`, `SmallPtrSet`, `APInt`, `KnownBits`, pattern matching via `SDPatternMatch`.

The RVV lowering repeatedly uses target helper routines visible by call but not defined in this chunk, such as `getContainerForFixedLengthVector`, `convertToScalableVector`, `convertFromScalableVector`, `getDefaultVLOps`, `getDefaultScalableVLOps`, `getAllOnesMask`, `computeVLMax`, `lowerScalarInsert`, `getVSlidedown`, and `getVSlideup`.

**Integration Role**

This chunk sits in the backend lowering path between generic LLVM IR/SelectionDAG operations and RISC-V instruction selection. It normalizes high-level vector, VP, masked, FP, and scalar operations into RISC-V-specific DAG nodes or target intrinsics that later instruction selection can match to RVV, scalar ISA, CSR, or vendor-extension instructions.

A central pattern is converting fixed-length vectors into scalable RVV container types, lowering the scalable form, then converting back. This lets fixed-vector IR reuse RVV machinery while preserving fixed-vector semantics.

Memory lowering maps generic and VP memory nodes to RISC-V vector intrinsics such as `riscv_vle`, `riscv_vle_mask`, `riscv_vse`, `riscv_vse_mask`, `riscv_vlse`, `riscv_vsse`, `riscv_vluxei`, and `riscv_vsoxei`. Segment load/store intrinsics implement interleave/deinterleave fallbacks for factors greater than two.

`ReplaceNodeResults` participates in custom type legalization, especially where generic legalization would lose information needed to select RISC-V `*W`, packed, RV32 pair, or special FP conversion instructions.

The DAG-combine functions improve generated code before/after legalization by recognizing RISC-V-specific idioms: widening RVV ops, `shXadd`, `orc.b`, `brev8`, `czero`, vector reductions, bitfield insertion, memory-pair instructions, and VP reverse-to-strided-memory transforms.

**Risks And Edge Cases**

- Fixed-length vector handling is sensitive to container type, `VL`, `VLMAX`, LMUL, and `vscale`. Several paths manually compensate indices or slide values; off-by-one or wrong scaling would miscompile subvector/reverse/splice cases.
- Many transforms are guarded by subtarget feature bits. Incorrect feature predicates could emit unsupported instructions or miss profitable lowering.
- Mask vectors often need widening to `i8` and conversion back through `SETCC`; this is semantically delicate for EVL, passthru, and tail policy.
- Several code paths explicitly rely on `undef`, passthru, `freeze`, one-use checks, or known-zero/sign-bit analysis. These are important for poison/undef correctness and profitability.
- Gather/scatter comments state RVV indexed memory uses unsigned unscaled byte offsets; index truncation/extension must remain consistent with RVV semantics.
- FP strict comparison lowering has special qNaN handling because RVV compare instructions may not raise exceptions in the desired way.
- Some comments mark known limitations, e.g. manual splitting for LMUL=8 index promotion, VLMAX assumptions around `65536`, and deliberately imperfect undef handling in multiply expansion.
- Stack-spill fallback for interleave/deinterleave introduces memory traffic and depends on correct alignment, tuple type sizing, and chain management.
- Custom legalization for RV32/RV64 has many assert-backed assumptions; if earlier legalization changes node shapes, these paths may fail or silently miss optimizations.

**Study Notes**

- Track the fixed-vector pattern first: `getContainerForFixedLengthVector` → `convertToScalableVector` → RVV lowering → `convertFromScalableVector`.
- For RVV memory, compare unmasked and masked intrinsic operand layouts; the masked forms usually add `Mask`, `VL`, and policy operands.
- For VP operations, note that EVL is explicit and sometimes promoted/positioned carefully when mapping to `*_VL` nodes.
- `NodeExtensionHelper` is the main abstraction for widening-combine recognition. It classifies operands as zero/sign/FP/bf16 extensions, splats, or already-widened forms, then materializes `VW*`, `VFW*`, or `VWMULSU` nodes.
- `ReplaceNodeResults` is not ordinary lowering; it is type-legalization repair. Read it with the illegal/legal type transition in mind.
- Many combines are profitability-driven and phase-sensitive, using `DCI.isBeforeLegalize`, `isAfterLegalizeDAG`, one-use checks, and `hasMinSize`.
- Vendor extension paths are intentionally isolated by subtarget checks and usually provide alternate instruction selection opportunities without changing generic semantics.

### Chunk 4: `chunk-6a33c8fcfe4e-00004-of-00005`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

**Purpose:**  
This chunk implements a large part of RISC-V SelectionDAG lowering behavior: target-specific DAG combines, known-bit/sign-bit reasoning, custom pseudo expansion, ABI argument/return lowering, inline asm constraints, atomic expansion, memory access preferences, and vector/RVV-specific combines.

**Important symbols and behavior:**

- `RISCVTargetLowering::PerformDAGCombine` is the central combine dispatcher. It rewrites scalar, FP, vector, RVV, P-extension, and vendor-extension patterns into cheaper or more target-native nodes.
- Combine helpers optimize:
  - arithmetic/shift patterns: `performSRACombine`, `performSHLCombine`, `combineMinMaxToSat`
  - condition/select patterns: `combine_CC`, `tryDemorganOfBooleanCondition`, `performSELECTCombine`, `performVSELECTCombine`
  - vector construction/shuffle/load patterns: `performBUILD_VECTORCombine`, `performCONCAT_VECTORSCombine`, `performVECTOR_SHUFFLECombine`, `performINSERT_VECTOR_ELTCombine`
  - RVV widening/FMA/dot-product forms: `combineToVWMACC`, `combineVdot4aAccum`, `performVFMADD_VLCombine`, `performVECREDUCECombine`
  - truncate-to-saturating vector clips: `combineTruncToVnclip`, `combineTruncOfSraSext`
  - population-count lowering to `VCPOP_VL`: `combineToVCPOP`
- Gather/scatter handling includes signed-index legalization, narrowing, shuffle replacement, wider-operation matching, and VP gather/scatter support through `legalizeScatterGatherIndexType`, `matchIndexAsShuffle`, and `matchIndexAsWiderOp`.
- `computeKnownBitsForTargetNode`, `ComputeNumSignBitsForTargetNode`, `SimplifyDemandedBitsForTargetNode`, and `canCreateUndefOrPoisonForTargetNode` teach generic DAG logic about RISC-V target nodes such as `SELECT_CC`, `CZERO_*`, `READ_VLENB`, word shifts/divides, `SATI`, `USATI`, `FCLASS`, `VCPOP_VL`, and vector intrinsics.
- Custom inserter code lowers machine pseudos:
  - `ReadCounterWide` emits a retry loop on RV32.
  - `SplitF64Pseudo` / `BuildPairF64Pseudo` move f64 through stack slots, with endian handling.
  - quiet FP compare pseudos save/restore `FFLAGS`.
  - select pseudos expand into branch-and-PHI control flow, including cascaded-select optimization.
  - vector/floating round pseudos expand through compare, convert, sign-restore, and PHI sequences.
- ABI lowering:
  - `LowerFormalArguments`, `LowerCall`, and `LowerReturn` implement RISC-V calling convention lowering.
  - Helpers convert between ABI location types and value types, including custom f16/bf16/f32/f64 moves, fixed/scalable vector conversion, RV32 f64 splitting, packed P-extension vector pairs, indirect args, varargs save area, musttail indirect-arg forwarding, and interrupt function validation.
- Inline asm support maps constraints such as `r`, `f`, `R`, `vr`, `vd`, `vm`, compressed-register constraints, ABI register aliases, FP register aliases, and vector register aliases.
- Atomic lowering chooses between native atomics, masked intrinsics, compare-exchange expansion, and fences based on operation, size, ordering, and subtarget features such as `Zabha`, `Zacas`, `Zaamo`, `Zalrsc`, `Ztso`, and forced atomics.
- Memory lowering decisions include indexed/pre/post-indexed address modes for vendor extensions, misaligned-access policy, optimal vector memop type, jump-table encoding, libcall extension policy, and multiply-by-constant profitability.

**Dependencies and integration role:**

- Heavily depends on LLVM SelectionDAG APIs, `RISCVSubtarget`, `RISCVISD` node definitions, `RISCVInstrInfo`, `RISCVRegisterInfo`, `RISCVMachineFunctionInfo`, calling convention analyzers `CC_RISCV` / `RetCC_RISCV`, target intrinsics, and RVV type helpers.
- This file bridges target-independent IR/DAG semantics to RISC-V-specific DAG nodes and machine pseudos before instruction selection and after instruction selection.
- Subtarget feature checks are central: many transforms are gated on RVV, P extension, Zbb/Zfh/Zfinx/Zdinx, Ztso, atomics extensions, and vendor features.

**Risks and sharp edges:**

- Many combines rely on exact operand order, `hasOneUse()`, mask/VL equality, passthru being `undef`, or legal type checks. Small canonicalization changes elsewhere can disable or misfire patterns.
- Strict FP paths are intentionally avoided in some combines; changing them risks exception/rounding behavior.
- Custom inserters mutate CFG and PHIs; errors there can break machine CFG correctness, debug value placement, or call-frame state.
- ABI code has high risk around musttail, indirect arguments, split vectors, varargs, endian swaps, reserved registers, and interrupt attributes.
- Atomic and fence expansion must preserve ordering exactly; feature gating is correctness-critical.
- Vector memory combines must preserve chains, memory operands, alignment, masks, VL, and poison/undef assumptions.

**Study notes:**

- Read `PerformDAGCombine` as the index for target combine behavior, then follow helper functions by opcode family.
- For ABI behavior, study `LowerFormalArguments`, `LowerCall`, and `LowerReturn` together; they share custom type conversion and split-value conventions.
- For RVV codegen, focus on mask/VL conventions, fixed-to-scalable vector container conversions, and passthru semantics.
- For machine pseudos, trace from `EmitInstrWithCustomInserter` to each `emit*` helper to understand final CFG/instruction expansion.

### Chunk 5: `chunk-6a33c8fcfe4e-00005-of-00005`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

**Purpose:**  
This chunk implements late `RISCVTargetLowering` hooks for SelectionDAG/GISel interop, ABI register copy handling, vector/fixed-vector register part conversion, stack protector access, memory-operation legality, KCFI checks, atomic fence policy, stack probing, and target cost/legalization preferences.

**Important symbols and behavior:**

- `joinRegisterPartsIntoValue(...)`: reconstructs values from register parts, including inline-asm GPR pairs, rv32 `zdinx` `f64`, ABI `f16`/`bf16` passed as `f32`, and fixed-vector values carried in scalable RVV containers.
- Preceding visible logic for splitting values into parts handles tuple insertion and fixed-length vector to scalable vector conversion.
- `isIntDivCheap(...)`: treats integer division as cheap only under `minsize`, scalar-only, and within supported div/rem width.
- `finalizeLowering(...)`: computes max call frame size before delegating to base lowering.
- `preferScalarizeSplat(...)`: avoids scalarizing `zero_extend`/`sign_extend` splats to preserve widening instruction matches.
- `getIRStackGuard(...)`: uses target-specific TLS stack guard offsets for Fuchsia, Android, and explicit `"tls"` stack protector guard configuration.
- `isLegalStridedLoadStore(...)` / `isLegalFirstFaultLoad(...)`: gate RVV memory operations on V support, fixed-vector RVV enablement where relevant, legal element types, and unaligned-vector-memory policy.
- `EmitKCFICheck(...)`: inserts `RISCV::KCFI_CHECK` before supported indirect call/tail-call pseudos and marks the target register non-renamable.
- `getRegisterByName(...)`: resolves asm register names and rejects registers that are not reserved by ABI/user policy.
- `getTargetMMOFlags(...)`: maps LLVM nontemporal metadata into RISC-V-specific `MachineMemOperand` flag bits.
- `isCtpopFast(...)` / `getCustomCtpopCost(...)`: expose scalar/vector population count profitability based on `cpop`-like extensions or `Zvbb`.
- `shouldInsertFencesForAtomic(...)`: selects fence insertion behavior for load/store atomics depending on `Zalasr`, `Ztso`, and seq-cst semantics.
- `fallBackToDAGISel(...)`: allows GISel for selected scalar/vector operations and RVV intrinsics, but falls back for tuple types, struct-return RVV intrinsics, and many scalable-type cases.
- `BuildSDIVPow2(...)`: optionally lowers signed division by power-of-two using conditional-move-style expansion when division is not cheap and short forward branch IALU support exists.
- `findRepresentativeClass(...)`: normalizes small integer VTs to XLen and `f16`/`bf16` to `f32` when finding register classes.
- `hasInlineStackProbe(...)`, `getStackProbeSize(...)`, `lowerDYNAMIC_STACKALLOC(...)`, `emitDynamicProbedAlloc(...)`: implement inline stack probing for dynamic allocas using `RISCVISD::PROBED_ALLOCA` and a generated probing loop.
- `getRoundingControlRegisters()`: exposes `FRM` and `FFLAGS` when floating-point or Zfinx support is present.
- `isReassocProfitable(...)`: blocks reassociation that would hide vector multiply-accumulate opportunities.

**Dependencies and generated inputs:**

- Uses LLVM SelectionDAG, MachineFunction, MachineBasicBlock, MachineMemOperand, IRBuilder, Intrinsic, metadata, and TargetLowering APIs.
- Depends heavily on `RISCVSubtarget`, `RISCVInstrInfo`, `RISCVRegisterInfo`, `RISCVMachineFunctionInfo`, and RISC-V extension predicates such as `hasVInstructions`, `hasStdExtZalasr`, `hasStdExtZtso`, `hasStdExtZvbb`, `hasCPOPLike`, and `hasShortForwardBranchIALU`.
- Includes generated matcher/table files:
  - `RISCVGenAsmMatcher.inc`
  - `RISCVGenSearchableTables.inc`

**Integration role:**  
This is target-lowering glue between LLVM IR/SelectionDAG/GISel and RISC-V machine code. The visible code controls ABI-sensitive value packing, RVV legality, target-specific metadata propagation, stack safety instrumentation, KCFI lowering, atomic lowering strategy, and generated machine-basic-block expansion for probed dynamic stack allocation.

**Risks and edge cases:**

- Vector register part conversion relies on precise scalable/fixed vector bit-size divisibility and matching element-size assumptions; incorrect container sizing could miscompile ABI copies.
- Stack guard TLS offsets are hard-coded for Fuchsia and Android; correctness depends on platform ABI stability.
- `getRegisterByName` intentionally fatal-errors on non-reserved registers, which is important for inline asm/global register use but can surprise callers.
- Nontemporal metadata handling assumes a valid RISC-V domain value in range `1..5`; invalid metadata triggers assertion behavior.
- `shouldInsertFencesForAtomic` has nuanced behavior for `Zalasr + Ztso`, especially seq-cst load/store exceptions.
- `emitDynamicProbedAlloc` mutates CFG and stack pointer directly; successor/PHI transfer and probe-size alignment are correctness-critical.

**Study notes:**

- Read this chunk alongside the corresponding declarations in `RISCVISelLowering.h` and RISC-V pseudo instruction definitions to understand custom `RISCVISD::*` nodes.
- The fixed-length vector handling shows LLVM’s common RVV strategy: convert fixed vectors into scalable containers for register transport, then extract/convert back.
- The stack probing path is split into DAG lowering (`PROBED_ALLOCA`) and machine-instruction expansion (`emitDynamicProbedAlloc`), which is a useful pattern for target-specific CFG-generating pseudos.
- GISel support is deliberately partial here; `fallBackToDAGISel` documents which operations are considered ready and which scalable/RVV cases still require DAG selection.

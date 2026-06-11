# Research: sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`
Chunk count: 11

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00001-of-00011_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00002-of-00011_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00003-of-00011_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00004-of-00011_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00005-of-00011_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00006-of-00011_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00007-of-00011_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00008-of-00011_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00009-of-00011_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00010-of-00011_research.md` |
| 11 | 2621440-2635283 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp/chunk-5454361a227a-00011-of-00011_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5454361a227a-00001-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

Partial view of the X86 SelectionDAG lowering implementation. This chunk primarily covers `X86TargetLowering` construction and early helper utilities used to decide legality, custom lowering, vector shuffles, constant extraction, folding, and target-specific DAG transforms.

**Purpose**

This file configures how LLVM SelectionDAG legalizes and lowers generic IR/DAG operations for X86. The constructor is the central registry of X86 operation actions: it maps `ISD::*` nodes and `MVT` value types to `Legal`, `Custom`, `Expand`, `Promote`, or `LibCall`, depending on subtarget features such as SSE, AVX, AVX512, FP16, BF16, BMI, GFNI, XOP, AMX, and OS/ABI constraints.

**Important Symbols And Configuration**

- Hidden command-line tuning flags:
  - `x86-experimental-pref-innermost-loop-alignment`
  - `x86-br-merging-base-cost`
  - `x86-br-merging-ccmp-bias`
  - `x86-br-merging-likely-bias`
  - `x86-br-merging-unlikely-bias`
  - `x86-widen-shift`
  - `mul-constant-optimization`
- `X86TargetLowering::X86TargetLowering(...)`:
  - Registers scalar integer classes: `GR8`, `GR16`, `GR32`, `GR64`.
  - Registers FP/vector classes conditionally: x87 `RFP*`, SSE/AVX `FR*`, `VR128/256/512`, AVX512 mask `VK*`, AMX `TILE`.
  - Sets legal/custom/expanded operation handling for arithmetic, FP conversion, atomics, branches, selects, vector ops, masked load/store/gather/scatter, intrinsics, and strict FP.
  - Establishes DAG combines via `setTargetDAGCombine(...)`.
  - Sets memcpy/memset/memmove/memcmp expansion thresholds and loop/function alignment.
- ABI/platform-sensitive hooks:
  - `useLoadStackGuardNode`
  - `useStackGuardXorFP`
  - `emitStackGuardXorFP`
  - Windows/MSVC f32 libcall promotion quirks
  - Darwin/MachO stack guard handling
  - Win64 custom i128 arithmetic/conversion lowering
- Operation decision helpers:
  - `mayFoldLoad`, `mayFoldLoadIntoBroadcastFromMem`, `mayFoldIntoStore`
  - `shouldReduceLoadWidth`
  - `decomposeMulByConstant`
  - `isCheapToSpeculateCttz`, `isCheapToSpeculateCtlz`
  - `canMergeStoresTo`
  - `preferredShiftLegalizationStrategy`
- Shuffle/vector helpers:
  - `isTargetShuffle`, `isTargetShuffleVariableMask`
  - `canWidenShuffleElements`, `scaleShuffleElements`, `growShuffleMask`
  - `extractSubVector`, `insertSubVector`, `widenSubVector`
  - `collectConcatOps`, `splitVector`, `splitVectorOp`
  - `getTargetShuffleMask` begins near the end of the chunk and decodes target shuffle nodes through `X86ShuffleDecode.h`.
- Constant/vector constructors:
  - `getConstVector`
  - `getZeroVector`
  - `getOnesVector`
  - `getTargetConstantBitsFromNode`
  - `X86::isConstantSplat`

**Dependencies**

This code is tightly integrated with LLVM CodeGen and X86 backend internals:

- X86 backend headers: `X86ISelLowering.h`, `X86Subtarget`, `X86InstrBuilder`, `X86InstrInfo`, `X86MachineFunctionInfo`, `X86IntrinsicsInfo`, `X86ShuffleDecode`.
- SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDNode`, `LoadSDNode`, `BuildVectorSDNode`, `ShuffleVectorSDNode`, `TargetLowering`.
- LLVM IR and target abstractions: `CallingConv`, `Function`, `Module`, `GlobalAddressSDNode`, `Intrinsic`, `TargetOptions`, `CodeModel`.
- MC/lowering infrastructure for symbols, relocation-sensitive addressing, and constant pools.
- Subtarget feature predicates drive most behavior: `hasSSE2`, `hasAVX`, `hasAVX512`, `hasVLX`, `hasBWI`, `hasDQI`, `hasFP16`, `hasBF16`, `hasBMI`, `hasGFNI`, etc.

**Integration Role**

This file is a major policy layer between LLVM’s target-independent DAG and X86 instruction selection. It tells legalization which generic operations can become native X86 instructions, which need target-specific lowering, and which should be expanded or turned into libcalls. Later lowering and instruction selection depend on these actions being consistent with available register classes, subtarget features, ABI rules, and instruction patterns.

The helper functions in this chunk support later combines/lowering by recognizing foldable loads, constant vector forms, target shuffles, vector split/concat patterns, bitselect forms, mask-vector widening, and AVX512 widening behavior on non-VLX targets.

**Risks**

- The constructor is large and feature-matrix-heavy; changing one operation action can affect many subtargets and legalizer phases.
- Several settings intentionally override earlier defaults. Ordering matters, especially around SSE/AVX/AVX512/FP16/BF16 blocks.
- ABI and OS special cases are embedded in lowering policy; incorrect changes can cause wrong libcalls, invalid relocations, or ABI-incompatible code.
- Vector mask handling is subtle: AVX512 `i1` vector types use k-register classes and sometimes require widening to `v8i1`/`v16i1`.
- Constant/shuffle recognition handles undef and zero sentinels specially; treating partial undef bits incorrectly can produce invalid folds.
- Load folding is constrained by volatility, alignment, subtarget memory-folding support, and relocation requirements such as `MO_GOTTPOFF`.

**Study Notes**

Start by reading the constructor as a feature-gated legality table rather than ordinary procedural code. The repeated pattern is:

`if subtarget feature exists -> add register class -> mark operations Legal/Custom; otherwise Expand/Promote/LibCall`.

Important conceptual clusters:

- Scalar integer lowering: division/remainder and high multiply are expanded into multi-result forms; overflow ops are custom.
- FP lowering: x87, SSE, f128, strict FP, f16, BF16, and Windows libcall behavior each have separate policy.
- Vector lowering: default vector ops are mostly expanded, then enabled selectively for SSE, AVX, AVX2, AVX512, FP16, BF16.
- Atomics: max atomic width depends on `CMPXCHG8B/16B`; many atomic ops are custom.
- Shuffles and constants: many helpers canonicalize masks and constants so later DAG combines can match X86-specific instructions.
- AVX512 without VLX often widens narrower operations to 512-bit and extracts the low subvector afterward.

### Chunk 2: `chunk-5454361a227a-00002-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

This chunk is deep in LLVM’s X86 SelectionDAG lowering logic, focused mainly on vector shuffle recognition/lowering and `BUILD_VECTOR` lowering. It translates generic DAG vector constructs into X86-specific DAG nodes such as `PSHUFB`, `VPERMV`, `VBROADCAST`, `PACKSS/PACKUS`, `UNPCKL/UNPCKH`, `PALIGNR`, `BLENDI`, `EXPAND`, and AVX-512 mask operations.

Important symbols and responsibilities:

- `getTargetShuffleMask`, `getTargetShuffleAndZeroables`, `getTargetShuffleInputs`: decode X86 target shuffle nodes into abstract shuffle operands plus masks, including sentinel values for undef/zero lanes.
- `computeZeroableShuffleElements`, `resolveTargetShuffleFromZeroables`, `resolveZeroablesFromTargetShuffle`: track lanes that are undef or known zero, enabling cheaper shuffle forms.
- `getFauxShuffleMask`: recognizes non-shuffle DAG nodes that can be modeled as shuffles, including `AND`, `OR`, `CONCAT_VECTORS`, `INSERT_SUBVECTOR`, scalar/vector inserts, packs, shifts, rotates, broadcasts, and extends.
- `EltsFromConsecutiveLoads`, `combineToConsecutiveLoads`, `findEltLoadSrc`: detect build-vector or shuffle patterns assembled from consecutive scalar loads and replace them with wider vector loads, zero-extending loads, broadcasts, or reverse-load-plus-shuffle patterns.
- `lowerBuildVectorAsBroadcast`, `LowerBUILD_VECTOR`, and helpers such as `LowerBuildVectorv16i8`, `LowerBuildVectorv8i16`, `LowerBuildVectorv4x32`, `LowerBUILD_VECTORvXi1`, `LowerBUILD_VECTORvXbf16`: choose efficient X86 lowering strategies for `BUILD_VECTOR`.
- Horizontal/add-sub recognition: `isAddSubOrSubAdd`, `isFMAddSubOrFMSubAdd`, `lowerToAddSubOrFMAddSub`, `isHopBuildVector`, `LowerToHorizontalOp` detect scalar element patterns that can become `ADDSUB`, FMA add/sub variants, or horizontal add/sub instructions.
- Shuffle lowering helpers: `isShuffleEquivalent`, `isTargetShuffleEquivalent`, lane-crossing/repeated-mask checks, unpack/blend/pack/rotate/truncate matchers, and lowering functions such as `lowerShuffleWithPSHUFB`, `lowerShuffleWithUNPCK`, `lowerShuffleWithPACK`, `lowerShuffleAsBlend`, `lowerShuffleAsVTRUNC`, `lowerShuffleAsBitRotate`, `lowerShuffleAsByteRotate`.

Key dependencies visible in the chunk:

- LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDNode`, `BuildVectorSDNode`, `ShuffleVectorSDNode`, `LoadSDNode`, `MemSDNode`.
- LLVM scalar/vector type system: `EVT`, `MVT`, `APInt`, `APFloat`, `Type`, `Constant`, `ConstantVector`.
- X86 target hooks and opcodes: `X86ISD::*`, `X86Subtarget`, `Subtarget.hasAVX*`, `hasSSE*`, `hasVLX`, `hasBWI`, `hasVBMI`, `hasXOP`, `hasFP16`, `hasBF16`, etc.
- DAG memory modeling: `MachineMemOperand`, `MachinePointerInfo`, frame object alignment, load ordering via `makeEquivalentMemoryOrdering`.
- Known-bits/demanded-elements queries: `DAG.MaskedValueIsZero`, `DAG.MaskedVectorIsZero`, `DAG.ComputeNumSignBits`.

Integration role:

This code sits between generic vector IR/legalized DAG nodes and X86 instruction selection. Its main job is to canonicalize many semantically equivalent vector constructions into X86-friendly DAG nodes so later instruction selection can emit compact SIMD instructions. It is especially sensitive to subtarget feature gates: the same logical shuffle may become `PSHUFB`, `VPERMV`, `PALIGNR`, `BLENDI`, AVX-512 masked moves, unpack sequences, or fallback shuffle DAGs depending on available ISA features.

Risks and correctness concerns:

- Shuffle masks use several conventions: ordinary `-1` undef, `SM_SentinelUndef`, `SM_SentinelZero`, unary vs binary index spaces, fake-unary remapping, lane-local remapping, and byte-level masks. Off-by-one or wrong index-space conversions would silently miscompile vector code.
- Many transforms depend on undef/zero semantics. Treating undef as zero, or preserving freeze/undef incorrectly, can change observable behavior.
- Load-combining logic must preserve memory ordering, alignment, volatility/atomic restrictions, non-temporal behavior, and dereferenceability. The chunk explicitly avoids volatile/atomic and updates memory ordering for merged loads.
- Recursion is guarded with `SelectionDAG::MaxRecursionDepth`; new recursive matching must preserve these limits to avoid compile-time blowups.
- Profitability is target-specific and fragile. Several comments note avoiding infinite combine loops, avoiding worse code for foldable shuffles, and preferring packs/truncations/blends only for certain subtargets.
- AVX-512/VLX/BWI distinctions are critical. Some transforms widen to 512-bit types when VLX is unavailable, while others avoid AVX-512 registers on 256-bit vectors.

Study notes:

- Read this chunk as a library of pattern recognizers rather than one linear lowering algorithm.
- The central abstraction is “represent this DAG node as inputs plus a shuffle mask”; many later decisions depend on whether that mask is lane-local, repeated, blend-like, pack-like, truncate-like, or rotate-like.
- `LowerBUILD_VECTOR` is the main dispatcher for build-vector lowering: it handles constants/undefs/zeros first, then special semantic patterns, then load/broadcast/vector-permute opportunities, then target-width decomposition and insertion/shuffle fallbacks.
- Subtarget predicates are not incidental; they define both legality and profitability.
- When modifying this area, tests should cover exact vector types, ISA feature combinations, undef/zero lanes, high-lane behavior, and memory operands where load folding or load combining is expected.

### Chunk 3: `chunk-5454361a227a-00003-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

This chunk is the core of X86 SelectionDAG vector-shuffle lowering. It pattern-matches LLVM `VECTOR_SHUFFLE` masks into target-specific X86 DAG nodes, choosing among SSE/AVX/AVX2/AVX-512 instructions based on vector width, element type, zeroable lanes, undef lanes, and `X86Subtarget` feature flags.

Important symbols include `lowerShuffleAsVALIGN`, `lowerShuffleAsByteShiftMask`, `matchShuffleAsShift`, `lowerShuffleAsShift`, `lowerShuffleWithSSE4A`, `lowerShuffleAsZeroOrAnyExtend`, `lowerShuffleAsElementInsertion`, `lowerShuffleAsBroadcast`, `lowerShuffleWithSHUFPS`, `lowerShuffleWithPERMV`, and width/type dispatchers such as `lower128BitShuffle`, `lower256BitShuffle`, and `lower512BitShuffle`. Type-specialized paths cover `v2i64`, `v2f64`, `v4i32`, `v4f32`, `v8i16`, `v16i8`, wider AVX/AVX-512 variants, and `vXi1` mask vectors.

The lowering depends heavily on LLVM SelectionDAG infrastructure: `SDValue`, `SelectionDAG`, `SDLoc`, `MVT`, `APInt`, `ShuffleVectorSDNode`, `LoadSDNode`, and target opcodes under `X86ISD`. It also relies on many visible and externally defined shuffle helpers such as `isSequentialOrUndefInRange`, `isShuffleEquivalent`, `is128BitLaneCrossingShuffleMask`, `is128BitLaneRepeatedShuffleMask`, `getZeroVector`, `getConstVector`, `extract128BitVector`, `splitVector`, and `lowerShuffleAsBlend`.

Integration-wise, this chunk sits between generic LLVM shuffle IR/DAG representation and X86 instruction selection. It emits target DAG nodes like `PSHUFD`, `PSHUFB`, `SHUFP`, `VPERMV`, `VPERM2X128`, `VALIGN`, `VSHLDQ`, `VSRLDQ`, `UNPCKL/H`, `PACKUS`, `INSERTPS`, `EXTRQI`, `INSERTQI`, `VBROADCAST`, and mask `KSHIFT` nodes. It also tries to preserve load folding opportunities by detecting foldable loads and choosing broadcast or permute forms that can consume memory operands.

Major risks are correctness around mask interpretation, especially sentinel undef values, zeroable lanes, source index offsets, lane boundaries, and bitcasts between integer and floating-point domains. Many paths mutate masks in place, recurse, or commute operands, so small changes can cause subtle miscompiles or missed combines. Profitability choices are target-sensitive: the code frequently branches on `hasAVX2`, `hasVLX`, `hasBWI`, `hasVBMI`, `hasSSE41`, `hasSSSE3`, `hasSSE4A`, `hasFP16`, and microarchitecture predicates such as `preferLowerShuffleAsShift`.

Study notes: read this as a decision tree from most specific/cheap patterns to generic fallbacks. The 128-bit paths establish the base lowering vocabulary; 256-bit and 512-bit paths either use wider native instructions or split/decompose into narrower shuffles. Pay special attention to the distinction between single-input shuffles (`V2.isUndef()`), binary blends, zero/undef masks, lane-crossing masks, and repeated-lane masks. The `vXi1` section is separate because AVX-512 mask registers lack general shuffle instructions, so it uses mask shifts, subvector insert/extract, bitwise AND, or sign-extend/shuffle/truncate strategies.

### Chunk 4: `chunk-5454361a227a-00004-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

Partial chunk of X86 SelectionDAG lowering, focused on vector shuffles, vector element ops, address/TLS lowering, FP/int conversions, truncation/extension, comparisons, and x86-specific arithmetic/test formation.

**Purpose**

This code lowers generic LLVM SelectionDAG nodes into x86-specific DAG nodes or legal generic sequences based on subtarget features. It is heavily feature-gated by SSE, AVX, AVX2, AVX-512, AVX512VL/BW/DQ/FP16/BF16, XOP, x87, target OS/ABI, PIC mode, and code model.

**Important Symbols And Logic**

- `lowerVECTOR_SHUFFLE` is the central vector shuffle lowering entry point. It canonicalizes undef/zero masks, attempts element widening, canonicalizes horizontal-op inputs, normalizes constants, optionally commutes operands, then dispatches by vector width to `lower128BitShuffle`, `lower256BitShuffle`, `lower512BitShuffle`, or `lower1BitShuffle`.
- `canonicalizeShuffleMaskWithCommute` prefers masks with more elements from operand 1, with tie-breakers based on low-half usage, index sums, and odd-index count.
- `canCombineAsMaskOperation` prevents shuffle widening when AVX-512 maskable arithmetic/logical ops should remain visible.
- `LowerVSELECT` handles soft f16 bitcasts, constant-condition blend conversion, AVX-512 mask conversion, SSE4.1 variable blends, subtarget-specific splitting, and type-specific recasts.
- `LowerEXTRACT_VECTOR_ELT` / `LowerINSERT_VECTOR_ELT` contain many profitability paths for scalar-vector movement, including AVX-512 mask-vector `i1` handling via `KSHIFTR`, `INSERT_SUBVECTOR`, widening, `PEXTR*`, `PINSR*`, `INSERTPS`, blends, and 128-bit lane extraction/insertion.
- `LowerGlobalOrExternal`, `LowerConstantPool`, `LowerJumpTable`, `LowerBlockAddress`, and TLS helpers lower symbolic addresses into wrapped target nodes such as `X86ISD::Wrapper`, `WrapperRIP`, `GlobalBaseReg`, GOT loads, and target global/external nodes.
- TLS lowering covers ELF general dynamic, local dynamic, initial exec, local exec, Darwin TLVP calls, and Windows TLS array/index addressing.
- FP/int conversion lowering includes:
  - `LowerSINT_TO_FP`, `LowerUINT_TO_FP`
  - `LowerFP_TO_INT`, `FP_TO_INTHelper`
  - vectorized extracted casts
  - x87 `FILD`, `FIST`, `FISTP` stack-slot sequences
  - AVX512DQ/FP16/BF16 optimized paths
  - strict-FP chain-preserving variants
- Vector extension/truncation helpers use AVX, AVX-512, `PACKSS`, `PACKUS`, `VPMOV*`, `PSHUFB`, shuffles, and mask-register operations depending on type legality and available ISA.
- `LowerVSETCC` lowers integer and FP vector compares, including AVX-512 mask compares, SSE/AVX packed compares, XOP `VPCOM*`, unsigned compare transforms, min/max compare tricks, and saturated subtract compare tricks.
- Scalar compare/test helpers (`EmitTest`, `EmitCmp`, `LowerAndToBT`, `getBT`) form x86 flag-producing nodes such as `X86ISD::CMP`, `TEST`-like compares, arithmetic-with-flags nodes, and `BT`.

**Dependencies And Integration Role**

This code depends on LLVM SelectionDAG infrastructure: `SelectionDAG`, `SDValue`, `SDNode`, `MVT/EVT`, `SDLoc`, `APInt/APFloat`, `KnownBits`, `MachineFunction`, `MachineFrameInfo`, `MachinePointerInfo`, and target lowering APIs.

It integrates tightly with x86 target-specific namespaces and nodes: `X86ISD::*`, `X86II::*`, `X86::CondCode`, x86 address spaces, subtarget feature queries, and ABI classifications. Many generated nodes are intended to match TableGen patterns later during instruction selection.

**Configuration And Feature Gates**

Major behavior is controlled by `X86Subtarget` predicates:

- ISA: `hasSSE1/2/3/41/42`, `hasSSSE3`, `hasAVX`, `hasAVX2`, `hasAVX512`, `hasVLX`, `hasBWI`, `hasDQI`, `hasFP16`, `hasBF16`, `hasF16C`, `hasXOP`, `hasAVX10_2`.
- Register preferences: `useAVX512Regs`, `preferMaskRegisters`, `canExtendTo512DQ`, `hasInt256`.
- ABI/platform: `is64Bit`, `isTargetELF`, `isTargetDarwin`, `isOSWindows`, `isTargetWin64`, `isTargetWindowsGNU`, `isTarget64BitLP64`.
- Codegen policy: PIC style, code model, soft-float, x87 availability, min-size, opt-for-size, strict FP, and no-implicit-float attributes.

**Risks And Edge Cases**

- Many paths depend on subtle legality/profitability assumptions. Incorrect feature checks can produce illegal DAG nodes or miss better instruction selection.
- Strict-FP paths must preserve chains and avoid spurious exceptions, especially when widening vectors with undef lanes. Several comments note strict-FP exception concerns.
- Floating-point conversion tricks have rounding-mode hazards. Some are explicitly disabled under strict FP because they produce `-0.0` for zero under round-toward-negative.
- TLS and symbol lowering are ABI-sensitive. Wrapper kind, PIC base addition, GOT/stub loads, and TLS descriptor behavior must match object format and relocation rules.
- Vector truncation with `PACKSS/PACKUS` relies on known sign/zero bits to avoid saturation changing values.
- Some comments identify known correctness gaps, such as missing invalid exceptions for promoted FP-to-int conversions.
- Many transforms use `hasOneUse`, foldability, and split-cost assumptions; changing DAG combine behavior can affect profitability or correctness.

**Study Notes**

Read this chunk as a set of target-specific legalization overrides rather than independent algorithms. The recurring pattern is:

1. Check type/subtarget legality.
2. Prefer native x86 instruction forms when available.
3. Otherwise widen, split, bitcast, shuffle, or synthesize using x87/stack memory.
4. Preserve strict-FP chains where required.
5. Return `SDValue()` when generic legalization should handle the case.

Important themes are canonicalization before matching, avoiding unnecessary lane-width changes, using mask registers for AVX-512, and exploiting x86 flag-producing instructions for compares and tests.

### Chunk 5: `chunk-5454361a227a-00005-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

This chunk is a dense middle section of X86 SelectionDAG lowering. Its purpose is to turn generic LLVM DAG ops, intrinsics, and ABI hooks into X86-specific DAG nodes (`X86ISD::*`), feature-gated idioms, or libcalls when direct instruction selection is not appropriate.

**Purpose and integration role**
- Central lowering paths here include comparisons/flags (`emitFlagsForSetcc`, `LowerSETCC`, `LowerSELECT`, `LowerConditionalBranch`), overflow ops (`LowerXALUO`, `LowerMULO`), vector extends/shifts/mul/minmax/bitops, ABI/runtime hooks (`LowerDYNAMIC_STACKALLOC`, `LowerVASTART`, `LowerVAARG`, `LowerVACOPY`), EH/frame handling, FP environment/rounding, and large intrinsic dispatchers (`LowerINTRINSIC_WO_CHAIN`, `LowerINTRINSIC_W_CHAIN`).
- The file acts as the bridge between generic DAG semantics and X86 instruction forms, especially by reusing flags-producing ops, selecting mask/register forms, and specializing behavior by subtarget capability.

**Important symbols and configuration**
- Heavy reliance on `X86ISD::*` target opcodes: compare/test (`CMP`, `FCMP`, `KTEST`, `PTEST`, `TESTP`, `BT`), arithmetic with flags (`ADD`, `SUB`, `ADC`, `SBB`, `SMUL`, `UMUL`), cmov/setcc (`CMOV`, `SETCC`, `SETCC_CARRY`), vector ops (`SELECTS`, `FSETCCM`, `GF2P8AFFINEQB`, `PHMINPOS`, `PMULUDQ`, `PCMPGT`), memory intrinsics (`MGATHER`, `MSCATTER`, trunc-store ops), and ABI/runtime ops (`DYN_ALLOCA`, `SEG_ALLOCA`, `VAARG_*`, `RDPKRU`, `WRPKRU`, `EH_RETURN`).
- Subtarget feature predicates are the main configuration surface: `hasAVX512`, `hasBWI`, `hasDQI`, `hasVLX`, `hasInt256`, `hasXOP`, `hasGFNI`, `hasSSE41`, `hasAVX10_2`, `canUseCMOV`, `useAVX512Regs`, `isOSWindows`, `isCallingConvWin64`, `usesWindowsCFI`, etc.
- ABI/OS-specific state appears via `MachineFunction`, `X86MachineFunctionInfo`, `WinEHFuncInfo`, `MachineFrameInfo`, `MachineMemOperand`, `RTLIB`, `CallingConv`, and personality classification helpers.

**Dependencies visible in this chunk**
- Generic DAG APIs: `SelectionDAG`, `SDValue`, `SDLoc`, `EVT`/`MVT`, `ISD::*`, `CondCodeSDNode`, `ConstantSDNode`, `MachinePointerInfo`.
- X86-specific helpers and policies: `TranslateX86CC`, `EmitCmp`, `EmitTest`, `LowerAndToBT`, `MatchVectorAllEqualTest`, `EmitAVX512Test`, `getSETCC`, `splitVector*`, `getTargetVShift*`, `getMaskNode`, `getZeroVector`, `LowerCallTo`, `makeLibCall`.
- The code assumes later DAG combines / isel understand these target nodes and may erase temporary forms such as explicit `SETCC` or split compare sequences.

**Key behavior in this chunk**
- Integer compare lowering aggressively reuses existing flag-setting ops, recognizes bit-test and vector-test patterns, and special-cases constants like `0`, `1`, `INT_MIN`, and `-1`.
- `LowerSELECT` is especially optimized: it folds compare-with-zero patterns into arithmetic/bitwise forms, prefers using compare flags directly, widens illegal `i8` cmovs, and has scalar-FP blend lowering via SSE/AVX/AVX512 mask forms.
- Vector extension/store/load logic is feature-sensitive: mask vectors (`i1`) get scalarized or widened depending on AVX512DQ/BWI/VLX; illegal wide stores may be split or scalarized only when non-volatile/simple.
- Intrinsic lowering is table-driven plus large manual switch handling for mask/SAE/rounding variants, gather/scatter/prefetch, timestamp/XCR/PKRU access, crypto/keylocker, atomic bit-test/update ops, and compare/mask idioms.
- ABI/runtime sections lower dynamic alloca, SysV `va_list` layout, Win64 and EH-specific hooks, trampolines, frame/return-address access, and Win64 `i128`/FP conversion libcalls.
- FP environment code materializes x87 control-word / MXCSR save-restore sequences and explicitly encodes rounding-mode translation.
- Bit and arithmetic custom lowerings cover `CTLZ`, `CTTZ`, reductions, abs/avg/minmax/fminimum/fmaximum, saturated add/sub, absolute difference, wide/vector multiply, overflowing multiply, and many vector shift fallback strategies.

**Risks and subtle points**
- Correctness depends on precise flag semantics. Many transforms replace compares with arithmetic/test/bit-test forms; any mismatch in condition code or zero/sign handling would silently miscompile.
- Several transforms rely on one-use checks or RAUW-sensitive behavior (`LowerSELECT` refreshes operands after `LowerSETCC`), so DAG mutation order matters.
- FP paths are semantically delicate: NaN propagation, signed-zero ordering, strict FP chains, AVX10.2 compare behavior, and SAE/current-direction validation are all explicitly handled.
- Vector mask width/casting is easy to get wrong: `i8` scalar masks, `v1i1`, `vXi1`, sign-extend/truncate behavior, and zero-filling before bitcasts recur throughout.
- Wide store/load splitting intentionally avoids volatile/non-simple ops; doing otherwise would violate memory semantics.
- EH/frame/trampoline code is ABI-encoded and assumes specific register/prologue conventions; mistakes here break unwinding or nested-function calls rather than producing obvious local failures.
- Several paths deliberately return `SDValue()` to defer to generic expansion when a feature is missing or a form is unsupported; this is an important part of the contract.

**Study notes**
- Read the compare/branch family together: `emitFlagsForSetcc` -> `LowerSETCC` -> `LowerSELECT` -> `LowerConditionalBranch`.
- The intrinsic dispatchers are easier to follow by grouping on mask/rounding policy rather than by switch size.
- For vector legalization patterns, track three recurring strategies: split to narrower lanes, widen to legal element sizes, or reinterpret through bitcasts/shuffles.
- For shifts and multiply, the code repeatedly trades unsupported per-lane operations for wider-lane ops, mask fixups, GFNI tricks, or shuffle-and-recombine patterns.
- For ABI work, note the explicit divergence between SysV x86-64, Win64, split-stack, stack probing, and Windows EH/CFI handling.

### Chunk 6: `chunk-5454361a227a-00006-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

Partial view of X86 SelectionDAG lowering logic. This chunk handles many target-specific rewrites from generic LLVM IR/DAG operations into X86-friendly DAG nodes, plus pseudo-instruction expansion into MachineBasicBlocks.

**Purpose and Integration Role**

This code is part of `X86TargetLowering`, the X86 backend bridge between generic LLVM operations and X86 instruction selection. The central dispatcher here is `X86TargetLowering::LowerOperation`, which routes opcodes such as shifts, rotates, atomics, bit operations, masked memory ops, gathers/scatters, casts, FP conversions, and target intrinsics into specialized lowering helpers. `ReplaceNodeResults` complements it by custom-legalizing illegal result types after type legalization.

The latter part of the chunk enters custom inserter code: pseudo machine instructions such as CMOV/selects, `xbegin`, `va_arg`, stack probing allocas, split-stack allocas, retpoline/LVI thunks, and SjLj setjmp/longjmp support are expanded into explicit MachineBasicBlock control flow and target instructions.

**Important Symbols and Behavior**

Shift and rotate lowering:
- `LowerShift` tail handles byte/word vector shifts with multiple strategies:
  - GFNI path using `X86ISD::GF2P8MULB`, `X86ISD::PSHUFB`, and `BITREVERSE` for byte shifts.
  - Constant vXi8 SRA/SRL via i16 extension, multiply, `VSRLI`, and `PACKUS`.
  - AVX512BW v64i8 variable shifts by splitting even/odd byte lanes into v32i16, shifting, then selecting lanes.
  - Staged variable shifts using sign-bit masks and `BLENDV`/`VSELECT`.
- `LowerFunnelShift` lowers `ISD::FSHL`/`ISD::FSHR` for scalar and vector types, using constant-splat expansion, unpack-to-wider lanes, variable shifts, split fallback, or X86 `FSHL`/`FSHR` nodes.
- `LowerRotate` handles vector `ROTL`/`ROTR`; notable paths include GFNI affine byte rotate, unpack-based funnel-style lowering, staged byte rotate by 4/2/1 with mask selects, and multiply-based rotate for vXi16/v4i32.

Atomics:
- `needsCmpXchgNb`, `shouldExpandAtomicStoreInIR`, `shouldExpandAtomicLoadInIR`, and `shouldExpandAtomicRMWInIR` decide whether IR atomics become native operations, cmpxchg loops, bit-test intrinsics, or compare-arithmetic intrinsics.
- `FindSingleBitChange` recognizes power-of-two, inverted power-of-two, and `1 << x` patterns for `bts`/`btr`/`btc`.
- `emitBitTestAtomicRMWIntrinsic` rewrites suitable atomic OR/XOR/AND users into X86 atomic bit-test intrinsics.
- `emitCmpArithAtomicRMWIntrinsic` rewrites recognized atomic RMW plus compare patterns into condition-code-producing X86 atomic intrinsics.
- `lowerIdempotentRMWIntoFencedLoad`, `emitLockedStackOp`, `LowerATOMIC_FENCE`, and `lowerAtomicArith` encode X86 memory ordering choices, including using locked stack operations as ordering barriers.

Bit and population operations:
- `LowerBITCAST` includes special vector mask-to-scalar handling via `MOVMSK`, plus MMX/f64 paths.
- `LowerCTPOP`, `LowerVectorCTPOP`, `LowerVectorCTPOPInRegLUT`, and `LowerHorizontalByteSum` implement scalar small-width LUT/multiply tricks, SSSE3 byte LUT popcount via `PSHUFB`, VPOPCNTDQ widening, and byte horizontal sums using `PSADBW`.
- `LowerBITREVERSE` supports XOP `VPPERM`, GFNI `GF2P8AFFINEQB`, SSSE3 nibble LUTs, scalar-vector round trips, and wider scalar/vector decomposition.
- `LowerCLMUL` maps carryless multiply to `PCLMULQDQ` when allowed.
- `LowerPARITY` uses parity flag for byte-sized cases and XOR folding otherwise.

Masked/gather/scatter memory:
- `ExtendToType` widens vectors with undef or zero fill.
- `LowerMLOAD`, `LowerMSTORE`, `LowerMGATHER`, and `LowerMSCATTER` widen non-VLX AVX512 masked operations to 512-bit types when required, preserve passthrough behavior, and emit `X86ISD::MGATHER`/`MSCATTER`.
- `visitMaskedLoad` and `visitMaskedStore` lower v1 masked memory ops through conditional load/store nodes using flags from `SUB 0, mask`.

Other DAG lowering:
- `LowerADDRSPACECAST` implements X86 address-space pointer casts with zero/sign extend or truncate.
- `LowerGC_TRANSITION` emits a target `NOOP`.
- `LowerCVTPS2PH` custom-splits wide FP-to-half conversion.
- `LowerPREFETCH` drops unsupported non-data prefetches without `PREFETCHI`.
- `isInlineAsmTargetBranch` parses inline asm operand usage to classify `call`/`jmp` memory operands as branch targets.

Type legalization in `ReplaceNodeResults`:
- Handles illegal/wide results for X86 target nodes and generic operations, including wide vector conversions, i256/i512 integer ops, shifts/funnel shifts via AVX512 vector operations, CTPOP/CTLZ/CTTZ for wide integers, vector truncation/extension, FP/int conversions, strict FP variants, gather widening, atomic cmpxchg pairs, atomic loads, MMX bitcasts, and f16 extraction.
- Important dependencies include `mayFoldIntoVector`, `widenSubVector`, `getEXTEND_VECTOR_INREG`, `getMaskNode`, `concatSubVectors`, and many X86ISD target nodes not defined in this chunk.

Legality/cost hooks:
- Addressing legality is implemented by `isLegalAddressingMode`, including code model, PIC, RIP-relative, and scale restrictions.
- Misc hooks include `isBinOp`, `isCommutativeBinOp`, truncate/zext profitability, FMA profitability, select folding profitability, shuffle legality, jump-table permission, and preferred switch condition type.

MachineBasicBlock custom inserters:
- `emitXBegin` expands RTM `xbegin` into main/fall/sink blocks with PHI result.
- `EmitVAARGWithCustomInserter` implements SysV x86-64 `va_arg` selection between register save area and overflow area.
- `EmitLoweredSelect`, `EmitLoweredCascadedSelect`, and helpers lower CMOV pseudos into branch/PHI CFG, including cascaded and same-condition CMOV sequences.
- `EmitLoweredProbedAlloca` emits dynamic stack probing loops.
- `EmitLoweredSegAlloca` emits split-stack allocation logic and calls `__morestack_allocate_stack_space`.
- `EmitLoweredCatchRet`, `EmitLoweredTLSCall`, and `EmitLoweredIndirectThunk` handle EH, Darwin TLS calls, and retpoline/LVI thunk calls.
- `emitSetJmpShadowStackFix`, `emitEHSjLjSetJmp`, and partial `emitLongJmpShadowStackFix` handle SjLj state and CET shadow-stack save/restore support.

**Dependencies and Configuration Inputs**

This code is heavily controlled by `X86Subtarget` feature predicates: `hasGFNI`, `hasSSSE3`, `hasSSE41`, `hasAVX2`, `hasAVX512`, `hasVLX`, `hasBWI`, `useBWIRegs`, `hasXOP`, `hasPCLMUL`, `hasVPOPCNTDQ`, `hasCDI`, `hasFP16`, `hasAVX10_2`, `avoidMFence`, `hasMFence`, retpoline/LVI settings, code model, PIC mode, and target ABI mode.

It depends on LLVM SelectionDAG APIs (`SelectionDAG`, `SDValue`, `MVT`, `EVT`, `SDLoc`), IR classes (`AtomicRMWInst`, `LoadInst`, `StoreInst`, `Instruction`, pattern matching), Machine IR classes (`MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineMemOperand`), X86 target enums/registers/opcodes (`X86ISD`, `X86::`, `Intrinsic::x86_*`), and helper routines defined elsewhere in the file/backend.

**Risks and Fragile Areas**

The visible code has many feature-dependent fast paths where legality and profitability depend on exact vector width, element type, and subtarget. Incorrect predicates can produce illegal DAG nodes or miss required splitting/widening, especially around AVX512 without VLX/BWI.

Atomics are semantically sensitive. The cmp-arith and bit-test rewrites depend on strict use-pattern recognition and replacement of users; mistakes can change returned old/new values, condition semantics, or memory-ordering behavior. The idempotent RMW-to-load path explicitly needs a fence for correctness.

Custom inserters mutate CFG and PHIs directly. Risks include incorrect successor transfer, stale EFLAGS liveness, kill flags, call-frame sizes, or PHI operand mapping, especially in cascaded CMOV and SjLj paths.

Wide integer legalization for i256/i512 uses vector operations and masks. These paths are compact but subtle: carry propagation, lane shifts, funnel shifts, and CTLZ/CTTZ compression all depend on exact mask bit ordering.

**Study Notes**

Read this chunk as a catalog of X86 lowering strategies rather than one linear algorithm. The key pattern is: prefer target instructions when legal, widen/split vectors when profitable, otherwise return `SDValue()` to let generic legalization expand.

For backend study, focus on these flows:
- `LowerOperation` dispatch path for normal custom lowering.
- `ReplaceNodeResults` path for illegal result types.
- `shouldExpand*InIR` plus `emit*Intrinsic` path for IR-level atomic expansion decisions.
- Custom inserter paths where pseudos become real CFG.

Many comments encode the intended algebraic equivalence, for example byte shifts via GFNI, funnel shifts through unpacked wider lanes, rotate via shifts/OR, or atomic compare patterns via condition codes. Those comments are important because the code often builds low-level DAGs whose correctness is otherwise hard to see locally.

### Chunk 7: `chunk-5454361a227a-00007-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

Partial chunk covers X86 SelectionDAG lowering/custom insertion and a large body of target-specific optimization hooks.

**Purpose:** expands X86 pseudo-instructions into machine instructions, handles SjLj exception dispatch/longjmp details, patchable calls, AMX tile pseudo lowering, x87 control-word-sensitive operations, and performs X86-specific known-bits, sign-bits, demanded-elements, and shuffle-chain combines.

**Important symbols/configuration:**
- `emitEHSjLjLongJmp`, `SetupEntryBlockForSjLj`, `EmitSjLjDispatchBlock`: implement setjmp/longjmp and SjLj EH dispatch. They inspect pointer size, build loads/jumps, create dispatch/trap/continuation blocks, jump tables, successors, register masks, and frame references.
- CET/shadow stack support is guarded by module flag `"cf-protection-return"` and uses `emitLongJmpShadowStackFix`.
- `emitPatchableEventCall`: wraps patchable event calls in call-frame setup/destroy pseudos and marks the frame as stack-adjusting.
- `EmitInstrWithCustomInserter`: central pseudo expansion switch. Visible cases include indirect thunks, catchret, segmented/probed alloca, TLS, CMOV pseudos, x87 precision/rounding conversions, `XBEGIN`, VAARG, SjLj, patchpoints, cmpxchg/mwaitx RBX/base-pointer handling, preallocated call setup/args, and AMX tile pseudo lowering.
- AMX helpers map tile immediates to `TMM0..TMM7`, lower pseudo tile ops to real `TILE*`/`TDP*` instructions, and update `X86MachineFunctionInfo` AMX program model.
- Optimization hooks include `targetShrinkDemandedConstant`, `computeKnownBitsForTargetNode`, `ComputeNumSignBitsForTargetNode`, `SimplifyDemandedVectorEltsForTargetShuffle`, and partial `SimplifyDemandedVectorEltsForTargetNode`.

**Dependencies and integration role:**
- Heavy use of LLVM CodeGen infrastructure: `MachineFunction`, `MachineBasicBlock`, `MachineInstrBuilder`, `MachineRegisterInfo`, `MachineJumpTableInfo`, `SelectionDAG`, `SDValue`, `KnownBits`, `TargetLoweringOpt`, and `DAGCombinerInfo`.
- X86-specific dependencies include `X86ISD::*`, `X86::*` opcodes/register classes, `X86Subtarget`, `X86InstrInfo`, `X86RegisterInfo`, `X86MachineFunctionInfo`, jump-table encodings, and many shuffle helper routines.
- The custom inserter bridges pseudo machine instructions produced by earlier lowering/legalization into concrete machine instruction sequences before later machine passes.
- The DAG combine code is a major backend optimization layer for recognizing cheaper X86 idioms, especially vector shuffles, broadcasts, blends, permutes, packed arithmetic, and load folds.

**Notable implementation details:**
- SjLj dispatch builds a call-site-to-landing-pad map, creates a jump table, rewires invoke successors to a single dispatch EH pad, and marks former landing pads as non-EH pads.
- Longjmp reloads FP/IP/SP from a memory context, emits `FrameDestroy` flags, and branches indirectly to the saved IP.
- x87 pseudo lowering temporarily saves/modifies/restores the x87 control word for extended precision addition and round-toward-zero integer stores.
- `LCMPXCHG8B` has special i686/base-pointer handling: it precomputes complex addresses with `LEA32r` when register allocation would otherwise be overconstrained.
- `LCMPXCHG16B_NO_RBX` and `MWAITX` preserve RBX when it is also the base pointer, introducing save vregs and special pseudos.
- Shuffle combining is extensive: it matches unary/binary shuffles, permutes, blends, unpacks, packs, byte shifts, rotates, `PSHUFB`, `VPERMV`, `VPERMV3`, `VALIGN`, `PALIGNR`, `INSERTPS`, `SHUFP*`, `VPERM2X128`, and widening/extract-subvector patterns.
- Known-bits logic models X86 arithmetic/vector idioms such as `PSADBW`, `PMADDWD`, `PMADDUBSW`, `PDEP`, `PEXT`, `BZHI`, `PACKUS`, compares, shifts, broadcasts, conversion upper-zero behavior, and target shuffles.

**Risks / correctness sensitivities:**
- Many transforms depend on exact vector element counts, lane widths, mask sentinels, and legal type checks; off-by-one mask scaling or wrong lane-crossing assumptions can silently miscompile vector code.
- Several combines are gated on subtarget features (`SSE2`, `SSE3`, `SSSE3`, `SSE41`, `AVX`, `AVX2`, `AVX512`, `BWI`, `VBMI`, `VLX`, `XOP`, `FP16`, `EGPR`). Incorrect feature predicates can emit unsupported instructions.
- Memory-folding combines must preserve chains, memory operands, volatility/atomic restrictions, pointer info, alignment, and load replacement semantics.
- RBX/base-pointer handling is ABI-sensitive; incorrect live-in/save behavior could corrupt frame/base pointer state.
- SjLj successor rewiring and register-mask insertion affect EH control flow and register liveness globally.
- Recursive shuffle combining is explicitly bounded by `X86::MaxShuffleCombineDepth = 8`; raising or bypassing that could increase compile-time sharply.

**Study notes:**
- Read this chunk as two broad systems: machine pseudo expansion first, then DAG-level algebraic/vector optimization.
- For pseudo insertion, trace each case by asking: what virtual/physical registers are introduced, whether the old pseudo is erased, and what ABI/liveness invariants are preserved.
- For shuffle combines, focus on the mask model: sentinel values, mask scaling/narrowing/widening, unary vs binary inputs, and legality/subtarget gates.
- The optimization hooks often return `SDValue()` for “no change” and use `CombineTo` when replacing nodes with chain-sensitive memory effects.
- The chunk ends mid-`SimplifyDemandedVectorEltsForTargetNode` handling at `X86ISD::KSHIFTR`, so later demanded-element behavior is not visible here.

### Chunk 8: `chunk-5454361a227a-00008-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

**Purpose:** This chunk is dense X86 SelectionDAG combine/lowering logic. It specializes demanded-bits/elements analysis, undef/poison reasoning, bitcast/extract/select/cmov/multiply/shift combines, and recognizes vector idioms that map better to X86 instructions such as `MOVMSK`, `PTEST/TESTP`, `PSADBW`, `VPDPBUSD`, `PMADDWD`, `PMULDQ`, `VPMADD52`, `BLENDV`, and vector shifts.

**Important symbols/configuration:**
- `X86TargetLowering::SimplifyDemandedBitsForTargetNode` handles target nodes such as `VTRUNC`, `PMULDQ`, `PMULUDQ`, `ANDNP`, immediate vector shifts, blends, inserts/extracts, packs, broadcasts, `PCMPGT`, `MOVMSK`, `TESTP`, `CMOV`, `BEXTR`, `PDEP`, and `VPMADD52*`.
- `SimplifyMultipleUseDemandedBitsForTargetNode` peeks through multi-use nodes when only some bits/elements matter.
- `isGuaranteedNotToBeUndefOrPoisonForTargetNode` and `canCreateUndefOrPoisonForTargetNode` define target-node poison/undef behavior for shuffles, blends, packs, broadcasts, comparisons, bit logic, masks, and selected intrinsics.
- `combineBitcastvxi1`, `combineBitcastToBoolVector`, and `combineCastedMaskArithmetic` optimize conversions between AVX512 `vXi1` mask vectors and scalar integers, often avoiding GPR/k-register crossings or scalarization.
- `combineExtractVectorElt` coordinates many extract combines: shuffle peeking, scalar load replacement, SAD/dot-product recognition, predicate reductions, arithmetic reductions, FP scalarization, bool-mask extract lowering.
- `combineSelect`, `combineVSelectToBLENDV`, `combineSelectToMinMax`, `narrowVectorSelect`, and `combineCMov` rewrite selects/cmovs into cheaper X86 idioms.
- `combineSetCCEFLAGS` and helpers simplify EFLAGS producers/condition codes, including boolean `SETCC` tests, sign tests, `PTEST/TESTP`, `MOVMSK` comparisons, and atomic arithmetic flag reuse.
- `combineMul`, `reduceVMULWidth`, `combineMulToPMADDWD`, `combineMulToPMULDQ`, and `combineMulToPMADD52` select better multiply forms based on known bits, sign bits, constant multipliers, and subtarget cost hooks.
- Subtarget feature gates are central: `hasSSE1/2/3`, `hasSSSE3`, `hasSSE41`, `hasAVX`, `hasAVX2`, `hasAVX512`, `hasVLX`, `hasBWI`, `hasDQI`, `hasVNNI`, `hasAVXVNNI`, `hasIFMA`, `hasAVXIFMA`, `is64Bit`, `slowLEA`, `isPMULLDSlow`, `isPMULLQSlow`, `preferMovmskOverVTest`.

**Dependencies:** The code depends heavily on LLVM SelectionDAG APIs (`SelectionDAG`, `SDValue`, `SDNode`, `EVT/MVT`, `TargetLoweringOpt`, `DAGCombinerInfo`), bit reasoning (`APInt`, `KnownBits`, `ComputeNumSignBits`, `computeKnownBits`), X86-specific DAG nodes (`X86ISD::*`), generic DAG opcodes (`ISD::*`), X86 subtarget feature/cost queries, shuffle-mask helpers, memory nodes (`MemSDNode`, `MemIntrinsicSDNode`, `LoadSDNode`), and intrinsic IDs for MMX/SSE/AVX patterns.

**Integration role:** This is backend profitability and correctness glue between target-independent DAG combines and final X86 instruction selection. It rewrites generic IR-derived DAG patterns into target-friendly nodes before or after legalization, preserves memory ordering when replacing memory intrinsics/loads, and uses demanded-bits/elements information to shrink operations, remove unused vector lanes, and expose lower-cost X86 instruction forms.

**Risks:**
- Many transforms are only valid under precise subtarget and legalization-phase constraints; incorrect gating can produce illegal nodes or worse code.
- Undef/poison handling is subtle, especially for shuffles, `vXi1` masks, blends, and demanded element rewrites.
- Memory combines must preserve chains and ordering; this chunk explicitly uses `makeEquivalentMemoryOrdering` / value replacement in several places.
- Known-bits based rewrites for shifts, multiplies, `BEXTR`, `PDEP`, and `VPMADD52` are correctness-sensitive around bitwidths, sign extension, and out-of-range shift/control values.
- Several combines intentionally avoid AVX512 cases to preserve broadcast folding or k-register lowering; changing those assumptions can affect both performance and legality.

**Study notes:**
- Read this as a catalog of X86 DAG idiom recognizers: most helpers first prove legality/profitability, then build an equivalent `X86ISD` or simpler `ISD` node.
- Pay attention to phase checks such as `isBeforeLegalize`, `isBeforeLegalizeOps`, and `isAfterLegalizeDAG`; the same pattern may be desirable in one phase and unsafe in another.
- The demanded-bits/elements functions feed later combines by pruning unused inputs, narrowing vectors, and avoiding work on irrelevant lanes.
- The select/cmov/EFLAGS code is a good map of how LLVM avoids materializing booleans when existing flags or mask semantics can be reused.
- The multiply/reduction combines show how backend lowering exploits X86-specific horizontal, packed, and dot-product instructions from generic arithmetic trees.

### Chunk 9: `chunk-5454361a227a-00009-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

This chunk is a dense set of X86 SelectionDAG combine routines. Its purpose is to rewrite generic or partially lowered DAG nodes into cheaper X86-specific forms, mostly for vector shuffles, mask logic, horizontal ops, saturating truncation, masked memory operations, FMA negation folding, and flag-based scalar idioms.

Important visible symbols and transforms:

- `combineHorizOpWithShuffle`, `combineVectorPack`, `combineVectorHADDSUB`: fold `PACK`, `HADD`, `HSUB`, and shuffle combinations into cheaper post-shuffle or horizontal-op forms. These depend heavily on `getTargetShuffleInputs`, `scaleShuffleElements`, `resolveTargetShuffleInputsAndMask`, `SplitVector`, and subtarget feature checks such as `hasInt256`.
- `combineVectorShiftVar` and `combineVectorShiftImm`: simplify vector shifts, constant-fold vector shift results, merge adjacent shifts, convert byte-aligned logical shifts into shuffle combines, and run demanded-bits cleanup.
- `combineVectorInsert`: handles out-of-range poison for `INSERT_VECTOR_ELT`, scalar-to-vector insertion from undef, paired constant insert widening, and shuffle-recursive insertion combines.
- `combineAnd`, `combineOr`, `combineXor`, `combineAndnp`: central bitwise DAG combiners. They cover MOVMSK sinking, shift distribution, `PACKSS` distribution, FP-logic conversion, `ANDNP`, BMI/BMI2 idioms, AVX512 mask-select recovery, GFNI immediate folding, bool-vector bitcast handling, and demanded-bits simplification.
- `combineCompareEqual`: recognizes boolean logic of `SETCC`s sourced from the same FP compare and rewrites to scalar/vector FP compare masks, including AVX512 `FSETCCM`.
- `combineAndLoadToBZHI`: recognizes loads from constant arrays shaped like `(1 << i) - 1` and rewrites the `and-load` sequence toward `bzhi`-selectable logic.
- `combineLoad`, `combineStore`, `combineMaskedLoad`, `combineMaskedStore`: memory combines for splitting slow 256-bit loads/stores, bool-vector load/store casting, constant-pool load sharing, masked one-element load/store scalarization, masked-load blend formation, saturating truncating masked stores, pointer address-space casts, and conditional-store (`CSTORE`) formation.
- `detectUSatPattern`, `detectSSatPattern`, `combineTruncateWithSat`, `combineVTRUNC`, `combineVTRUNCSAT`: identify signed/unsigned saturation around truncation and map them to `PACKSS`, `PACKUS`, `VTRUNCS`, `VTRUNCUS`, or truncating stores.
- `combinePMULH` and `detectPMADDUBSW`: recognize higher-half multiply and byte multiply-add saturation idioms, mapping them to `MULHU/MULHS` or `VPMADDUBSW`.
- `isHorizontalBinOp` and `combineToHorizontalAddSub`: detect shuffle-plus-add/sub patterns that correspond to X86 horizontal operations, with post-shuffle correction masks and AVX lane constraints.
- `isFNEG`, `negateFMAOpcode`, `combineFneg`, `getNegatedExpression`, `combineFMA`, `combineFMADDSUB`: track FP negation through bitcasts, shuffles, concats, inserts, XOR sign masks, and FMA opcode variants to eliminate explicit negates or select fused negative FMA forms.
- `combineFAnd`, `combineFAndn`, `combineFOr`, `combineX86FPLogicOp`: simplify FP logical ops and convert them to integer logical ops when profitable or required for legal vector lowering.
- `combineFMinFMax`, `combineFMinNumFMaxNum`: map min/max nodes to X86 min/max forms under NaN/signed-zero constraints, with explicit NaN-preserving select logic when needed.
- `combineSext`, `combineSignExtendInReg`, `combineToExtendCMOV`, `promoteExtBeforeAdd`, `combineExtSetcc`: promote or move extensions around CMOV, SETCC, mask arithmetic, vector-in-register extends, and no-wrap adds to expose better X86 codegen.

Key dependencies and configuration gates are subtarget feature predicates: `hasSSE1`, `hasSSE2`, `hasSSE3`, `hasSSSE3`, `hasSSE41`, `hasAVX`, `hasAVX2`, `hasAVX512`, `hasVLX`, `hasBWI`, `hasBMI`, `hasBMI2`, `hasGFNI`-style GFNI op availability via opcodes, `hasCCMP`, `hasFP16`, `hasAnyFMA`, `useAVX512Regs`, `is64Bit`, `useSoftFloat`, and legality queries through `TargetLowering`.

Integration role: these functions are not standalone lowering. They are local rewrite helpers called by the X86 DAG combiner dispatch elsewhere in this file. They create new `SDValue`s with `SelectionDAG`, update users through `DAGCombinerInfo::CombineTo`, add worklist entries, and rely on legality phase checks like `isBeforeLegalize`, `isBeforeLegalizeOps`, and `isAfterLegalizeDAG` to avoid producing illegal or premature target nodes.

Risks and correctness constraints:

- Many combines require `hasOneUse()` or `isOnlyUserOf()` to avoid duplicating expensive work or disrupting other combines.
- Undef handling is explicit and delicate, especially for vector constants, masks, splats, pack saturation, and masked memory operations.
- Several transforms are profitability-sensitive and feature-sensitive; producing AVX512, AVX2, BMI, or horizontal ops too early can regress codegen.
- Memory combines must preserve chain ordering and memory metadata. This chunk uses `makeEquivalentMemoryOrdering`, `TokenFactor`, `MachineMemOperand`, pointer info offsets, and range-clearing where representation changes.
- Flag-producing X86 nodes are fragile: `combineX86SubCmpForFlags`, `combineAndOrForCcmpCtest`, and ADC/SBB formation rewrite EFLAGS users and branch conditions, so condition-code inversion must be exact.
- Saturation detection relies on exact `smin/smax/umin` shapes and APInt masks; missed or over-broad matches could change signedness semantics.

Study notes:

- This code is best read as a catalog of target-specific peepholes, not a single algorithm.
- The recurring pattern is: prove shape, prove legality/profitability, preserve uses/chains, then emit a target node that instruction selection knows well.
- The most important local abstractions are `SelectionDAG`, `SDValue`, `EVT/MVT`, `APInt`, `DAGCombinerInfo`, `X86Subtarget`, and helper matchers from `SDPatternMatch`.
- Pay special attention to phase guards. A transform that is valid after legalization may be harmful or illegal before legalization, and this chunk often branches on that distinction.

### Chunk 10: `chunk-5454361a227a-00010-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

This chunk is a dense portion of X86 SelectionDAG lowering focused on DAG combine peepholes, vector canonicalization, EFLAGS-aware arithmetic, mask handling, FP conversion combines, and inline assembly constraint lowering.

Important visible integration point: `X86TargetLowering::PerformDAGCombine`. It dispatches many generic and X86-specific opcodes to local `combine*` helpers, including `combineSetCC`, `combineMOVMSK`, gather/scatter combines, `combineCMP`, `combineAdd`, `combineSub`, vector concatenation/extraction/insertion combines, FP conversion combines, PMADD/PCLMUL/BMI combines, and intrinsic/MMX fixups.

Key DAG combine areas:
- Setcc/comparison combines: `combineSetCC`, `combineX86SetCC`, `combineBrCond`, `truncateAVX512SetCCNoBWI`, `combineAVX512SetCCToKMOV`.
- Mask/vector combines: `combineMOVMSK`, `combineKSHIFT`, `combineCONCAT_VECTORS`, `combineINSERT_SUBVECTOR`, `combineEXTRACT_SUBVECTOR`, `combineSCALAR_TO_VECTOR`.
- Arithmetic and EFLAGS combines: `combineCMP`, `combineX86AddSub`, `combineADC`, `combineSBB`, `combineAdd`, `combineSub`, `needCarryOrOverflowFlag`, `onlyZeroFlagUsed`.
- SIMD instruction recognition: `matchPMADDWD`, `matchPMADDWD_2`, `combineAddOfPMADDWD`, `matchVPMADD52`, `combinePMULDQ`, `combineVPMADD`, `combineVPMADD52LH`.
- FP conversion combines: `combineUIntToFP`, `combineSIntToFP`, `combineFPToSInt`, `combineFP_TO_xINT_SAT`, `combineFP16_TO_FP`, `combineFP_EXTEND`, `combineFP_ROUND`.
- Shuffle/concat optimization: `combineConcatVectorOps` is a large recursive helper that recognizes repeated subvector operations and rebuilds them as wider AVX/AVX512 operations when legal.
- Inline asm support: `parseConstraintCode`, `getConstraintType`, `getSingleConstraintMatchWeight`, `LowerXConstraint`, `LowerAsmOutputForConstraint`, `LowerAsmOperandForConstraint`, `getRegForInlineAsmConstraint`.

Configuration is heavily subtarget-driven. Visible feature gates include SSE1/SSE2/SSE41, AVX/AVX2, AVX512, AVX512BW/BWI, AVX512DQ/DQI, VLX, VNNI, IFMA/AVXIFMA, F16C, FP16, BF16, MMX, X87, BMI-family nodes, EGPR, NDD, ZU, soft-float, 32/64-bit mode, PIC style, and preferred vector width.

Dependencies are LLVM SelectionDAG infrastructure and X86 backend types: `SelectionDAG`, `SDNode`, `SDValue`, `SDLoc`, `EVT`, `MVT`, `TargetLowering::DAGCombinerInfo`, `X86Subtarget`, `X86ISD`, `ISD`, `APInt`, `KnownBits`, `BuildVectorSDNode`, `LoadSDNode`, `MaskedGatherScatterSDNode`, `MemSDNode`, `MachineFunction`, and target register classes such as `GR*`, `VR*`, `VK*`, `FR*`.

Integration role: this code runs during DAG combining to reshape LLVM IR-derived DAGs into forms that select efficiently to X86 instructions. It bridges generic operations to target-specific nodes such as `X86ISD::CMP`, `SETCC`, `CMOV`, `ADC`, `SBB`, `MOVMSK`, `VPMADDWD`, `VPMADD52L`, `PCLMULQDQ`, `VBROADCAST`, `SHUF128`, `VPERMV`, `CVTPH2PS`, and mask-register operations.

Risks and invariants:
- Many transforms depend on legalization phase checks such as `isBeforeLegalizeOps`, `isBeforeLegalize`, `isAfterLegalizeDAG`; moving them can create illegal types or miss canonical folds.
- EFLAGS transforms are delicate. Helpers explicitly inspect whether carry/overflow or only zero flag is used before rewriting arithmetic or compares.
- Memory combines must preserve chains and ordering, using `ReplaceAllUsesOfValueWith`, `makeEquivalentMemoryOrdering`, and memory operand metadata.
- Vector combines rely on legal type checks, fixed vector sizes, one-use constraints, constant splats, and subtarget features. Incorrect gating can regress AVX1/AVX2/AVX512 codegen.
- Strict FP combines must preserve chain results; several helpers special-case strict opcodes.
- Inline asm constraint handling is ABI-relevant because it maps user constraints to concrete register classes and immediate forms.

Study notes:
- `combineConcatVectorOps` is central for understanding wide-vector formation. It recursively recognizes repeated subvector operations and rewrites them into single wider target operations when profitable.
- `combineCMP`, `combineADC`, `combineSBB`, and `combineX86AddSub` are good entry points for learning how X86 EFLAGS are modeled in SelectionDAG.
- `combineSetCC` shows how generic comparisons are steered toward X86-friendly signed compares, AVX512 mask operations, and specialized vector forms.
- The FP16/BF16 paths show how hardware feature availability changes lowering strategy between native FP16, F16C conversion sequences, and integer bit manipulation for BF16.
- Inline asm code at the end is separate from DAG peepholes but equally target-critical: it parses GCC-style constraints, scores matches, lowers immediates, and maps constraints to X86 register classes.

### Chunk 11: `chunk-5454361a227a-00011-of-00011`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLowering.cpp`

Partial chunk from X86 instruction-selection lowering. The visible code covers target-specific lowering hooks for inline-asm register constraints, division cost modeling, split callee-saved-register handling, Swift error support, KCFI call checks, stack probing, and preferred loop alignment.

**Purpose and role:**  
This code adapts generic LLVM lowering decisions to X86 ABI, register-file, security, and platform requirements. It sits at the boundary between SelectionDAG/MachineInstr lowering and X86-specific machine code conventions.

**Important symbols and behavior:**

- Inline asm register constraint handling:
  - Maps x87 constraints like `{st(0)}` through `{st(7)}` and `{st}` to `FP*` registers and `RFP80*` classes.
  - Maps `{flags}` to `EFLAGS` / `CCRRegClass`.
  - Allows `{dirflag}` and `{fpsr}` only for clobbers via `VT == MVT::Other`.
  - Rejects registers unavailable in 32-bit mode or without AVX-512.
  - Reclassifies GR, FR, and VK physical registers to match requested value type.
  - Special-cases 64-bit integer constraints in 32-bit mode by modeling GCC-style fixed 32-bit register-pair classes.

- `X86TargetLowering::isIntDivCheap`:
  - Treats scalar integer division as cheap only under `minsize`.
  - Keeps vector integer division as expensive because X86 lacks native vector integer division.

- `initializeSplitCSR` / `insertCopiesSplitCSR`:
  - Enables split CSR only for 64-bit targets.
  - Copies callee-saved registers into virtual registers at entry and restores them before exits.
  - Currently expects only `GR64` registers.
  - Requires `nounwind`; comments note missing CFI pseudo-instruction emission.

- `supportSwiftError`:
  - Enables Swift error register support only in 64-bit mode.

- `EmitKCFICheck`:
  - Inserts `X86::KCFI_CHECK` before supported indirect calls/tail jumps.
  - For memory call operands, unfolds the load into `R11` before emitting the check.
  - Preserves additional call info and CFI type when replacing the original call.
  - Handles register calls and indirect thunk calls that target `_r11`.

- Stack probing:
  - `hasStackProbeSymbol` checks whether a probe-call symbol is active.
  - `hasInlineStackProbe` enables inline-asm probing only when requested by `probe-stack="inline-asm"` and not on Windows/UEFI/no-probe functions.
  - `getStackProbeSymbolName` honors explicit `probe-stack`, suppresses calls for inline probes, and defaults to Windows/UEFI ABI probing unless disabled.
  - `getStackProbeSize` defaults to `4096` via `stack-probe-size`.

- `getPrefLoopAlignment`:
  - Uses experimental innermost-loop alignment when explicitly configured; otherwise falls back to generic target lowering.

**Dependencies visible in chunk:**

- X86 target classes and register classes: `X86::GR*`, `X86::FR*`, `X86::VR*`, `X86::VK*`, `X86::RFP80*`.
- LLVM machine-code infrastructure: `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, `BuildMI`, `TargetInstrInfo`, `TargetRegisterInfo`.
- Target/ABI state: `Subtarget`, `X86RegisterInfo`, `X86MachineFunctionInfo`.
- LLVM IR attributes: `Attribute::MinSize`, `Attribute::NoUnwind`, `"probe-stack"`, `"stack-probe-size"`, `"no-stack-arg-probe"`.
- Runtime library hooks: `RTLIB::STACK_PROBE`.

**Risks and edge cases:**

- Inline asm constraint correctness is highly sensitive to register class selection, target mode, and value type. Wrong mapping can silently miscompile asm operands.
- x87 `{st(7)}` needs singleton handling because it is not generally allocatable.
- 32-bit handling of 64-bit GR constraints intentionally returns constrained register-pair classes; changing this may break GCC compatibility.
- KCFI memory-call unfolding assumes `R11` and specific call opcodes; unsupported opcodes hit `llvm_unreachable`.
- Split CSR lacks CFI emission and asserts `nounwind`, so generalizing it requires unwind-info work.
- Stack probing behavior depends on subtle precedence between function attributes, Windows/UEFI ABI defaults, Mach-O exclusion, and inline probing.

**Study notes:**

This chunk is mostly target integration glue rather than algorithmic lowering. The main theme is preserving ABI and encoding legality while adapting generic LLVM requests into exact X86 register classes and MachineInstr sequences. When studying or modifying it, track three axes carefully: requested LLVM value type, selected physical register/register class, and subtarget/platform legality.

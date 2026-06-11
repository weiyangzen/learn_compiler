# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp/chunk-60ca3889df69-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp/chunk-60ca3889df69-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp/chunk-60ca3889df69-00003-of-00004_research.md` |
| 4 | 786432-835892 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp/chunk-60ca3889df69-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-60ca3889df69-00001-of-00004`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

**Purpose:** Implements major portions of `PPCTargetLowering`, the PowerPC SelectionDAG lowering layer. This visible chunk configures legal/custom/expanded DAG operations by subtarget and ABI, recognizes vector shuffle/addressing patterns, lowers constants/globals/TLS/jump tables/block addresses, handles varargs/trampolines/inline asm, and begins formal/call argument lowering for PPC32 SVR4 and PPC64 SVR4.

**Important symbols/configuration:**
- Hidden `cl::opt`s tune backend behavior: preinc generation, unaligned loads/stores, sibling call optimization, jump table thresholds, perfect shuffle lowering, paired vector stores, AIX TLS model optimization limit, etc.
- `PPCTargetLowering::PPCTargetLowering` is the central capability matrix. It registers scalar/vector register classes and assigns `Legal`, `Custom`, `Expand`, `Promote`, or `LibCall` actions for many `ISD::*` opcodes based on `PPCSubtarget` features such as PPC64, SPE, Altivec, VSX, P8/P9/P10 vector support, PC-relative calls, MMA, paired vector memops, and AIX/ELF ABI.
- `initializeAddrModeMap()` maps PPC addressing forms (`AM_DForm`, `AM_DSForm`, `AM_DQForm`, `AM_PrefixDForm`) to `MemOpFlags`; this feeds instruction selection’s optimal load/store address matching.
- Shuffle recognizers include `PPC::isVPKUHUMShuffleMask`, `isVPKUWUMShuffleMask`, `isVPKUDUMShuffleMask`, `isVMRGLShuffleMask`, `isVMRGHShuffleMask`, `isVMRGEOShuffleMask`, `isVSLDOIShuffleMask`, `isSplatShuffleMask`, `isXXINSERTWMask`, `isXXSLDWIShuffleMask`, `isXXBR*ShuffleMask`, and `isXXPERMDIShuffleMask`.
- Address selectors include `SelectAddressRegReg`, `SelectAddressRegImm`, `SelectAddressRegImm34`, `SelectAddressRegRegOnly`, `SelectAddressPCRel`, and helpers for signed immediates and disjoint `OR` as address `ADD`.
- ABI lowering visible here includes `LowerFormalArguments_32SVR4`, `LowerFormalArguments_64SVR4`, `LowerVAARG`, `LowerVACOPY`, `LowerVASTART`, `LowerCall`, `LowerCall_32SVR4`, and the beginning of `LowerCall_64SVR4`.
- TLS lowering is split by ABI: `LowerGlobalTLSAddressAIX` and `LowerGlobalTLSAddressLinux`, with AIX-specific small TLS policy and local-dynamic to initial-exec optimization.
- Call/TCO helpers include `callsShareTOCBase`, `needStackSlotPassParameters`, `IsEligibleForTailCallOptimization_64SVR4`, `FinishCall`, descriptor indirect call preparation, TOC save/restore handling, and call opcode selection.

**Dependencies:** Heavy integration with LLVM CodeGen DAG APIs (`SelectionDAG`, `TargetLowering`, `CCState`, `MachineFunction`, `MachineFrameInfo`), PPC target descriptors/instruction info/register classes/subtarget state, IR types/globals/functions, MC/XCOFF symbols/sections, and target ABI calling convention tables from `PPCCallingConv.h`.

**Integration role:** This is a key bridge from target-independent LLVM IR/DAG nodes to PowerPC-specific machine DAG forms and ABI conventions. It determines what legalization does, what later PPC DAG-to-DAG instruction selection can match, how ABI-visible objects like arguments, return values, TLS addresses, TOC entries, jump tables, varargs, function descriptors, and tail calls are represented.

**Risks and sharp edges:**
- Constructor policy is highly feature-gated; incorrect subtarget predicates can silently select illegal instructions or miss profitable custom lowering.
- Endianness-sensitive vector shuffle recognizers are dense and easy to regress, especially where little-endian patterns swap operands.
- ABI paths diverge substantially across PPC32 SVR4, PPC64 ELFv1/v2, AIX, SPE, PC-relative, and descriptor/non-descriptor calls.
- TOC sharing and tail-call eligibility are correctness-sensitive; wrong assumptions can clobber TOC state or misuse stack parameter areas.
- TLS lowering has many relocation flag combinations; AIX small TLS paths also depend on object size and 32-bit/64-bit constraints.
- Address selection intentionally treats some provably-disjoint `OR`s as `ADD`s; correctness depends on `KnownBits` being sufficient.

**Study notes:**
- Start with the constructor to understand the target legality matrix; most later lowering choices assume those actions.
- Read the address mode comment before changing load/store patterns; changes likely require coordinated edits in `PPCISelLowering.h`, `PPCInstrInfo.td`, and DAG-to-DAG selectors.
- For ABI work, trace both formal argument lowering and call lowering together, since stack layout, register use, varargs save areas, and tail-call rules must match.
- For vector work, verify masks under both endian modes and feature levels; many helpers are intended for TableGen predicates.
- This chunk is partial: `LowerCall_64SVR4` continues beyond the provided text, so final call-lowering behavior cannot be fully summarized from this prompt alone.

### Chunk 2: `chunk-60ca3889df69-00002-of-00004`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

Partial chunk of PowerPC SelectionDAG lowering. It covers ABI call/argument lowering, returns, stack/dynamic allocation helpers, scalar and vector custom lowering, Power ISA feature-gated optimizations, intrinsic lowering, atomics, and Dense Math/MMA vector memory handling.

**Purpose and Integration Role**

This code is backend ABI and instruction-selection glue for LLVM’s PowerPC target. It maps LLVM IR/SelectionDAG operations into PPC-specific DAG nodes (`PPCISD::*`) or machine nodes (`PPC::*`) based on ABI, calling convention, endianness, pointer width, and subtarget features. The output feeds later instruction selection and frame lowering.

Major integration points visible:

- `PPCTargetLowering::LowerCall_AIX` and `LowerFormalArguments_AIX` implement AIX argument passing, stack layout, parameter save area handling, varargs, byval aggregates, and live-in register setup.
- `LowerReturn` and `CanLowerReturn` integrate with return CC assignment via `RetCC_PPC` / `RetCC_PPC_Cold`.
- Many `Lower*` functions custom-lower generic ISD nodes into PPC-specific DAG nodes.
- Vector lowering paths rely heavily on Altivec/VSX/P8/P9/P10/ISA Future feature checks.
- Memory lowering uses `MachineMemOperand`, `MachinePointerInfo`, fixed stack objects, token factors, and custom memory intrinsics.

**Important Symbols and Behavior**

- `CC_AIX`: central AIX calling convention assignment function. Handles GPR/FPR/VR allocation, parameter save area reservation, byval alignment, varargs float/vector duplication, and custom locations.
- `isGPRShadowAligned`: models AIX parameter save area alignment for GPR shadows; important for aligned byval/vector varargs.
- `getRegClassForSVT`: maps simple value types to PPC register classes for formal arguments.
- `mapArgRegToOffsetAIX`: maps AIX argument GPRs to stack parameter save area offsets.
- `LowerFormalArguments_AIX`: materializes incoming args from live-ins or stack, handles `save-reg-params`, varargs spill area, byval fixed objects, custom vector vararg locations, and parameter type metadata in `PPCFunctionInfo`.
- `LowerCall_AIX`: emits outgoing AIX call argument setup, including byval left-justification, vararg float/vector custom handling, TOC save for indirect calls, and `FinishCall`.
- `LowerSELECT_CC`: lowers eligible FP selects to `PPCISD::FSEL`, P9 min/max compare ops, or falls back for unsupported/unsafe cases.
- `convertFPToInt`, `LowerFP_TO_INT*`, `convertIntToFP`, `LowerINT_TO_FP*`: implement PPC-specific FP/int conversion sequences using direct moves, stack reuse, strict FP variants, FPCVT/LFIWAX/STFIWX, and ppcf128 special cases.
- `LowerBUILD_VECTOR`, `LowerVECTOR_SHUFFLE`, `LowerVPERM`: large vector constant, splat, shuffle, and permute lowering decision logic.
- `LowerINTRINSIC_WO_CHAIN` / `LowerINTRINSIC_VOID`: custom-lower many PPC intrinsics including rotate-mask builtins, BCD ops, MMA/Dense Math extract/insert, vector comparisons, thread pointer, test data class, ppcf128/f128 conversions, and cfence.
- `LowerVectorLoad` / `LowerVectorStore` plus DMF variants: split or assemble pair/accumulator/DMR register memory operations, with endian-aware ordering.
- `LowerATOMIC_CMP_SWAP` and `LowerATOMIC_LOAD_STORE`: handle narrow CAS zero-extension and i128 atomic load/store intrinsic expansion.
- `LowerIS_FPCLASS` / `getDataClassTest`: lower `IS_FPCLASS` via Power9 test-data-class instructions, with extra logic for normal and quiet/signaling NaN classification.

**Configuration and Feature Gates**

Behavior depends on:

- ABI/calling convention: AIX vs visible earlier SVR4/ELFv2 call path, `CallingConv::C`, `Cold`, `Fast`.
- Target width and endianness: `Subtarget.isPPC64()`, `Subtarget.isLittleEndian()`.
- ISA/features: `hasVSX`, `hasP8Vector`, `hasP8Altivec`, `hasP9Vector`, `hasP9Altivec`, `hasP10Vector`, `hasPrefixInstrs`, `isISA3_0`, `isISA3_1`, `isISAFuture`, `hasDirectMove`, `hasFPCVT`, `hasLFIWAX`, `hasSTFIWX`, `hasMMA`, `pairedVectorMemops`.
- Floating mode constraints: strict FP opcodes, `hasNoFPExcept`, `hasNoNaNs`, `hasNoInfs`, soft-float unsupported on AIX.
- Global/target options visible: `GuaranteedTailCallOpt`, `DisablePerfectShuffle`, `DisableP10StoreForward`, `DisableAutoPairedVecSt`.

**Dependencies**

Visible dependencies include LLVM CodeGen and DAG infrastructure: `SelectionDAG`, `SDValue`, `SDLoc`, `CCState`, `CCValAssign`, `MachineFunction`, `MachineFrameInfo`, `MachineMemOperand`, `MachinePointerInfo`, `TargetRegisterClass`, `APInt`, `APFloat`, `EVT`, `MVT`, and PPC-specific classes/enums such as `PPCSubtarget`, `PPCFunctionInfo`, `PPCFrameLowering`, `PPCISD`, `PPC::*` registers/opcodes, and `Intrinsic::ppc_*`.

The code also depends on helpers not defined in the chunk, such as `FinishCall`, `createMemcpyOutsideCallSeq`, `LowerMemOpCallTo`, `EnsureStackAlignment`, `combineVectorShuffle`, `combineBVLoadsSpecialValue`, `peekThroughBitcasts`, `hasInlineStackProbe`, and PPC shuffle-mask predicates.

**Risks and Edge Cases**

- ABI correctness is fragile: AIX byval alignment, left/right justification, vararg duplication, GPR shadowing, and parameter save area offsets must match external compiler/runtime expectations.
- Endianness affects many paths: byval placement, f32 stack slots, vector shuffle masks, splat indices, DMR/MMA register ordering, and ppcf128/f128 layout.
- Custom `CCValAssign::needsCustom()` paths assume adjacent custom locations in `ArgLocs`; malformed assignment order would break assertions or produce wrong args.
- Several unsupported modes fatal-error: AIX `f128`, AIX soft float, AIX guaranteed tail calls, AIX patchpoints.
- Memory ordering for load reuse is subtle. `canReuseLoadAddress` rewires chains via `makeEquivalentMemoryOrdering`; mistakes can miscompile around intervening stores.
- Strict FP paths require chain propagation. Some helpers explicitly avoid reuse for strict FP.
- Vector shuffle lowering contains many ISA-specific shortcuts; incorrect mask recognition can produce wrong lane ordering, especially on little-endian.
- There are visible assert conditions that appear suspicious in the chunk: `Idx->getSExtValue() >= 0 || Idx->getSExtValue() <= 3` accepts all integers logically; likely intended `&&`.
- Some comments note known quality issues: byval `memcpy` overuse, inefficient small aggregate handling, possible future optimization for byval register stores, and fallback/libcall cases.

**Study Notes**

Read this chunk as several subsystems rather than one flow:

1. ABI lowering: start with `CC_AIX`, then compare caller `LowerCall_AIX` with callee `LowerFormalArguments_AIX`.
2. Scalar custom lowering: returns, stack restore/dynamic alloc, `i1` load/store/truncate, FP/int conversion, rounding, shifts, overflow.
3. Vector lowering: build-vector constants, splats, shuffle recognition, VPERM lowering, vector compares, vector loads/stores.
4. Intrinsic lowering: maps frontend/builtin intrinsics into PPC nodes or machine instructions.
5. Feature-gated optimization: most transformations are conditional on subtarget flags and often preserve generic `Op` when instruction selection can handle it directly.

### Chunk 3: `chunk-60ca3889df69-00003-of-00004`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

This chunk is a dense middle section of PowerPC SelectionDAG lowering and DAG-combine logic. It handles custom lowering dispatch, result replacement during type legalization, pseudo-instruction expansion into machine control flow, atomic lowering, stack probing, vector combines, inline asm constraints, and target cost/legalization hooks.

Important visible symbols and responsibilities:

- `PPCTargetLowering::LowerOperation` dispatches many custom-lowered DAG opcodes: calls, addresses, TLS, varargs, stack ops, EH, loads/stores, FP/int conversions, vector ops, atomics, overflow ops, funnel shifts, rounding, `UCMP`, and VP load/store.
- `ReplaceNodeResults` custom type-legalizes selected nodes such as atomic loads, `READCYCLECOUNTER`, loop decrement intrinsics, `VAARG`, FP-to-int, vector truncate/scalar-to-vector, and FP extend.
- Atomic helpers:
  - `emitLoadLinked` / `emitStoreConditional` map 8/16/32/64-bit atomic operations to `lbarx/lharx/lwarx/ldarx` and `stbcx/sthcx/stwcx/stdcx` intrinsics.
  - `EmitAtomicBinary` emits hardware load-reserve/store-conditional loops.
  - `EmitPartwordAtomicBinary` emulates byte/halfword atomics with word-granularity `lwarx/stwcx` when partword atomics are unavailable.
  - `emitAtomicCmpSwapHardware` and `emitAtomicCmpSwapSoftware` split compare-and-swap into hardware-supported and word-emulated paths.
- `emitSelect` expands PPC select pseudos either to `ISEL` when available or to branch/PHI control flow.
- EH and stack support:
  - `emitEHSjLjSetJmp` / `emitEHSjLjLongJmp` lower SJLJ pseudo-instructions, saving/restoring LR, SP, BP, TOC, and frame-related state.
  - `hasInlineStackProbe`, `getStackProbeSize`, and `emitProbedAlloca` implement dynamic alloca stack probing with generated test/block/tail MBBs.
- `EmitInstrWithCustomInserter` is the central pseudo-expansion dispatcher for stackmaps, patchpoints, SJLJ, time-base reads, atomics, rounding-mode/FPSCR pseudos, transactional memory return pseudos, probed alloca, quadword splitting, and LQ/STQ pseudos.
- DAG combine logic includes optimizations for:
  - reciprocal/sqrt estimates;
  - consecutive load/store recognition;
  - boolean trunc/extend promotion between CR bits and GPRs;
  - `SETCC` rewrites, including subtraction-based unsigned compares, `xori` forms, i128 load equality to `vcmpequb.p`, and `sext(setcc x,0,eq)` to carry-based sequences;
  - build-vector combines for FP-to-int vectors, consecutive loads, vector sign-extend extracts, Power10 `LXVRZX`, and special constant patterns using `LXVKQ`/`XXSPLTIB`/`VSRQ`;
  - little-endian VSX load/store swaps;
  - byte-swap load/store formation;
  - vector reverse memory operations;
  - branch-on-vector-predicate and branch-on-store-conditional forms.
- Inline asm support covers constraint classification, weights, register-class selection, immediate constraint lowering, target intrinsic operand collection, and special handling for VSX/FPR/CR/LR constraints.

Key dependencies visible in the chunk:

- LLVM SelectionDAG classes: `SelectionDAG`, `SDValue`, `SDNode`, `LoadSDNode`, `StoreSDNode`, `MemSDNode`, `ShuffleVectorSDNode`, `DAGCombinerInfo`.
- Machine code infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `BuildMI`.
- PowerPC-specific namespaces and tables: `PPC`, `PPCISD`, `PPCInstrInfo`, `PPCSubtarget`, `PPCRegisterInfo`, generated `PPCGenAsmMatcher.inc`.
- LLVM intrinsics: many `Intrinsic::ppc_*` atomics, Altivec, VSX, transactional-memory, trap, and test-data-class intrinsics.
- Subtarget feature gates are central: `isPPC64`, `isLittleEndian`, `hasAltivec`, `hasVSX`, `hasP8Vector`, `hasP9Vector`, `hasP9Altivec`, `isISA3_1`, `hasPartwordAtomics`, `hasISEL`, `hasDirectMove`, `needsSwapsForVSXMemOps`, ABI checks, and CPU directive checks.

Integration role:

- This file is a bridge between target-independent IR/DAG operations and PowerPC-specific instruction selection behavior.
- It creates target DAG nodes such as `PPCISD::ADDC`, `SUBE`, `LXVD2X`, `STXVD2X`, `VCMP_rec`, `STORE_COND`, `LOAD_VEC_BE`, `STORE_VEC_BE`, `LXVRZX`, and machine opcodes such as `PPC::BCC`, `LWARX`, `STWCX`, `ISEL`-selected pseudos, and FPSCR operations.
- It also creates or rewrites machine CFG directly for pseudos whose semantics require loops, branches, PHIs, or special register side effects.

Risks and correctness hot spots:

- PPC64 carry behavior is explicitly sensitive to upper 32 bits; several combines zero-extend to i64 before using carry-producing ops.
- Atomic emulation depends on exact byte/halfword masking, shifting, endianness handling, and aligned word address calculation.
- Store-conditional branch combines must preserve chain/glue and memory ordering.
- Little-endian VSX lowering requires swaps and careful mem-intrinsic operand selection; using wrong base operand for intrinsics would miscompile.
- `MachineMemOperand` cloning/rebuilding matters, especially where range metadata is stripped for vectorized i128 compares.
- DAG RAUW patterns use handles/worklists because CSE may delete nodes during combines.
- FPSCR-related pseudos mutate rounding mode; saving/restoring and `NoFPExcept` propagation are correctness-sensitive.
- SJLJ lowering uses a non-libc-compatible buffer layout visible in comments; offsets must match paired setjmp/longjmp lowering.
- Inline asm register constraints include ABI-specific warnings and special register name handling; incorrect class selection can produce invalid assembly.

Study notes:

- Read this chunk as three layers: DAG lowering dispatch, machine pseudo expansion, then DAG-combine profitability/canonicalization.
- Many transformations are feature-gated; understanding `PPCSubtarget` predicates is essential before judging whether a combine is valid.
- The atomics code is the best example of how target lowering expands a single pseudo into explicit MBB loops.
- The vector code is highly endian-sensitive; always track whether values are memory order, vector lane order, or register bit order.
- The combines often trade generic canonical forms for PPC-specific instructions, so legality, profitability, and post-legalization timing are as important as semantic equivalence.

### Chunk 4: `chunk-60ca3889df69-00004-of-00004`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

This chunk implements PowerPC SelectionDAG lowering combines, address-mode selection helpers, libcall lowering, and selected IR atomic expansion hooks. It is backend code that rewrites generic DAG/IR constructs into PPC-specific nodes, intrinsics, or addressing forms when profitable and legal for the active subtarget.

Important symbols and behavior:

- `combineVectorShift`, `combineSHL`, `combineSRA`, `combineSRL` optimize vector shifts, including splat shift amounts and `shl x, 1` to `add x, x` for legal 64-bit vector cases.
- `combineADDToADDZE` rewrites `add X, zext(setcc Z, C)` into carry-producing/add-with-carry forms for PPC64 when constants fit signed 16-bit negated immediate constraints.
- `combineADDToMAT_PCREL_ADDR` folds constant adds into `PPCISD::MAT_PCREL_ADDR` global-address offsets when PC-relative calls are enabled and the final offset fits signed 34 bits.
- `combineADDToSUB` rewrites vector add-by-one into subtracting an all-ones vector when VSX is available.
- `combineTRUNCATE` avoids store/reload sequences for extracting halves of `f128` bitcasts by bitcasting to `v2i64` and extracting the correct endian-dependent lane.
- `combineMUL` replaces multiplication by constants near powers of two with shift/add/sub sequences, gated by CPU directive and size/profitability.
- `combineFMALike` toggles between FMA-like opcodes when operands can be cheaply negated, requiring legal FMA and `nsz` semantics.
- Tail-call and compare-mask hooks include `mayBeEmittedAsTailCall` and `isMaskAndCmp0FoldingBeneficial`.

Addressing-mode logic is a major integration point:

- `computeFlagsForAddressComputation`, `computeMOFlags`, and `getAddrModeForFlags` classify memory operands using `PPC::MOF_*` flags.
- Subtarget flags distinguish pre-P9/P9/P10/SPE behavior.
- Address forms include D-Form, DS-Form, DQ-Form, Prefix D-Form, PC-relative, and X-Form.
- `SelectOptimalAddrMode` converts those classifications into `Base`/`Disp` DAG operands, including frame-index fixups, 16-bit/34-bit immediates, `@lo` relocations, constant-address materialization, and PC-relative handling.
- `SelectForceXFormMode` forces indexed addressing for cases where folding an add is undesirable or impossible.

Libcall lowering in this chunk targets IBM MASS-style scalar math entries:

- `lowerToLibCall` builds a `TargetLowering::CallLoweringInfo`, handles argument/result extension, and preserves possible tail-call lowering.
- `lowerLibCallBase` gates conversion on `PPCGenScalarMASSEntries`, approximate-function flags, and finite/no-NaN/no-inf/no-signed-zero safety.
- `lowerPow`, `lowerSin`, `lowerCos`, `lowerLog`, `lowerLog10`, and `lowerExp` select finite or non-finite MASS names for `f32`/`f64`.

Atomic expansion hooks:

- `shouldInlineQuadwordAtomics` requires PPC64 plus quadword atomics.
- `shouldExpandAtomicRMWInIR` and `shouldExpandAtomicCmpXchgInIR` select masked intrinsics or compare-exchange/LLSC strategies.
- `emitMaskedAtomicRMWIntrinsic` and `emitMaskedAtomicCmpXchgIntrinsic` split `i128` values into low/high `i64` halves and call PPC-specific intrinsics, then reconstruct an `i128`.

Other visible helpers:

- `splitValueIntoRegisterParts` handles small integer scalar values split into `f64` register parts through zero-extension and bitcast.
- `hasMultipleConditionRegisters` reflects CR-bit usage.
- `isShuffleMaskLegal` rejects `i1` vector shuffle masks because those vectors are reserved for MMA/DM.
- `DAGCombineBitcast` and `GenerateVBPERM` optimize bit extraction from truncated vector masks using `ppc_altivec_vbpermq`, with endian-sensitive bit index construction.

Dependencies are almost entirely LLVM backend infrastructure: `SelectionDAG`, `DAGCombinerInfo`, `SDNode`/`SDValue`, `EVT`/`MVT`, `MachineFrameInfo`, `IRBuilderBase`, LLVM IR atomic instructions, PPC subtarget feature queries, PPC target opcodes, PPC intrinsics, and target memory operand/addressing flags.

Risks and details worth studying:

- Many transforms are legality- and subtarget-sensitive; missing a guard can create illegal DAG nodes or select instructions unavailable on older CPUs.
- Endianness affects constant splat detection, `f128` half extraction, and `vbpermq` bit index layout.
- Address-mode flag computation is dense and order-sensitive; changing flags can alter instruction selection broadly.
- Carry-based `ADDZE` transforms depend on one-use checks, condition-code shape, carry type (`i1` vs `i32`), and signed-immediate limits.
- Atomic `i128` lowering assumes quadword support and manually splits/reassembles halves, so ordering fences and intrinsic ABI shape are critical.
- MASS libcall lowering relies on fast-math-style flags; using finite variants without the required flags would be semantically unsafe.

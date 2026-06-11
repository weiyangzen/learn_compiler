# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.cpp/chunk-7860046123ad-00001-of-00002_research.md` |
| 2 | 262144-421927 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.cpp/chunk-7860046123ad-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7860046123ad-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.cpp`

Partial view of the LoongArch SelectionDAG lowering implementation. This chunk covers target lowering setup, many custom lowerings, vector shuffle legalization for LSX/LASX, TLS/global address lowering, intrinsic validation/lowering, node result replacement, and early DAG combines.

**Purpose**

This file teaches LLVM SelectionDAG how to turn generic LLVM IR/DAG operations into LoongArch-specific DAG nodes and pseudo-instructions. It is central to ABI- and codegen-sensitive behavior for LA32/LA64, floating-point ABIs, TLS models, atomics, vector extensions, and LoongArch intrinsics.

**Important configuration and symbols**

- `LoongArchTargetLowering::LoongArchTargetLowering` configures legal/custom/expanded operations by subtarget feature:
  - GR length via `Subtarget.getGRLenVT()`.
  - GPR/FPR register classes.
  - LSX 128-bit vector classes and LASX 256-bit vector classes.
  - LA64-specific custom legalization for `i32` arithmetic/shifts/div/rem/bit operations.
  - LA32-specific `i64` register/intrinsic handling.
  - FP feature gates for basic `F` and `D`.
  - LSX/LASX vector operation legality.
  - atomic size and cmpxchg limits, including 128-bit cmpxchg with `SCQ`.
- Hidden command-line options:
  - `loongarch-materialize-float-imm`: controls when FP constants are materialized directly vs constant pool.
  - `loongarch-check-zero-division`: declared here; not used in this visible chunk.
- `LowerOperation` dispatches generic DAG nodes to target-specific lowering helpers.
- `ReplaceNodeResults` handles type/legalization cases that require replacing illegal result types, especially LA64 `i32`, vector widening, FP conversions, intrinsics, and 128-bit cmpxchg.

**Dependencies**

This code depends heavily on LLVM CodeGen/SelectionDAG APIs and LoongArch backend definitions:

- Local backend headers: `LoongArchISelLowering.h`, `LoongArch.h`, machine function info, register info, subtarget, DAG info.
- MC target descriptors: base info, target desc, integer materialization helpers.
- LLVM DAG infrastructure: `SelectionDAGNodes`, `ISDOpcodes`, `RuntimeLibcallUtil`.
- IR/intrinsic definitions: `IntrinsicInst`, `IntrinsicsLoongArch`.
- Utility APIs: `KnownBits`, `MathExtras`, `VectorUtils`, debug/statistics.

**Integration role**

This file bridges LLVM generic operations and LoongArch instruction selection. Many lowerings emit `LoongArchISD::*` nodes that are expected to be selected later by TableGen patterns or custom instruction selection. It also emits LoongArch pseudo machine nodes such as `PseudoLA_PCREL`, `PseudoLA_GOT`, TLS pseudos, and `PseudoCmpXchg128*`, so it sits directly on the path from IR semantics to ABI-specific machine code.

Global address and TLS lowering are ABI-sensitive:
- `getAddr` chooses PC-relative, GOT, and large-code-model pseudo sequences.
- `lowerGlobalTLSAddress` selects GeneralDynamic, LocalDynamic, InitialExec, LocalExec, or TLSDESC handling.
- GOT loads are marked invariant/dereferenceable to aid MachineLICM.

**Major lowering areas**

- Scalar lowering:
  - Custom shift-parts lowering for multiword shifts.
  - `FRAMEADDR`, `RETURNADDR`, `EH_DWARF_CFA`, `VASTART`.
  - FP constant materialization through integer constants and `MOVGR2FR*`.
  - FP16/BF16 conversions, including libcalls where needed.
  - LA64 `i32` operations preserved as word operations using target-specific `*_W` nodes.
  - `SELECT`/`BRCOND` become LoongArch compare/select/branch nodes, with condition rewrites for branch-friendly forms.

- Vector lowering:
  - LSX/LASX operation legality is configured in detail.
  - `BUILD_VECTOR` supports constant splats, broadcast loads via `VLDREPL`, repeated sequences, and insertion-based construction.
  - `VECTOR_SHUFFLE` has extensive pattern matching for LSX and LASX:
    - splats: `VREPLVEI`, `XVREPLVEI`
    - four-element shuffles: `VSHUF4I`, `XVSHUF4I`
    - interleaves/packs/picks: `VPACKEV`, `VPACKOD`, `VILVH`, `VILVL`, `VPICKEV`, `VPICKOD`
    - element insertion/extraction forms: `VEXTRINS`, `XVEXTRINS`, `XVINSVE0`
    - byte shifts/rotates and zero/any extend patterns
    - fallback `VSHUF`/`XVSHUF`
  - LASX 256-bit shuffles are treated as two 128-bit lanes where possible, with special lane canonicalization and lane-permute fallback.
  - Vector reductions lower through horizontal add, shifts, and vector ops.

- Intrinsic lowering:
  - `lowerINTRINSIC_WO_CHAIN`, `lowerINTRINSIC_W_CHAIN`, and `lowerINTRINSIC_VOID` validate immediate ranges and feature requirements.
  - Error helpers emit frontend diagnostics and return undef/chain-safe values.
  - Many LSX/LASX intrinsics are range-checked by immediate bit width.
  - CSR, IOCSR, barrier, syscall, break, cache op, vector load/store, and vector store-element intrinsics receive custom handling.

**Risks and sharp edges**

- Shuffle lowering is large and order-sensitive; comments explicitly warn that pattern comparison order affects performance.
- Many helpers depend on exact vector widths, lane structure, and mask interpretation. Small mask bugs can silently produce wrong code.
- Several paths emit diagnostics and return undef/chain results; callers must preserve chain behavior correctly.
- `ReplaceNodeResults` contains many feature-conditional cases; missing a subtarget guard could miscompile LA32 vs LA64 or soft/hard float ABIs.
- Large code model support assumes LA64 and uses pseudo-instruction operands partly as matcher scaffolding.
- Constant materialization decisions rely on instruction-count heuristics and may affect code size/performance.
- Some comments contain TODO/FIXME notes around shuffle performance, vector patterns, and legalization coverage, indicating known incomplete optimization space.

**Study notes**

Start with the constructor to understand which DAG operations are Legal, Custom, Expanded, or LibCall for each subtarget feature. Then follow `LowerOperation` and `ReplaceNodeResults`; those are the primary dispatch points. For vector work, read `lowerVECTOR_SHUFFLE` first, then the 128-bit and 256-bit dispatchers before individual pattern helpers. For ABI work, focus on `getAddr`, TLS helpers, `lowerGlobalTLSAddress`, `lowerVASTART`, `lowerRETURNADDR`, and call/libcall conversion helpers.

### Chunk 2: `chunk-7860046123ad-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelLowering.cpp`

This chunk implements a large part of LoongArch SelectionDAG lowering, DAG combines, pseudo-instruction expansion, calling convention assignment, atomic lowering hooks, immediate legality, inline asm constraints, and target optimization hooks.

**Purpose and Integration Role**

The code is backend glue between LLVM IR/SelectionDAG and LoongArch machine instructions. It rewrites generic DAG nodes into LoongArch target nodes, expands LoongArch pseudos after instruction selection, assigns ABI locations for arguments/returns, and tells LLVM legalization/optimization which LoongArch-specific forms are legal or profitable.

Key integration points are:

- `LoongArchTargetLowering::PerformDAGCombine`
- `LoongArchTargetLowering::EmitInstrWithCustomInserter`
- `LowerFormalArguments`, `LowerCall`, `LowerReturn`
- atomic expansion hooks such as `shouldExpandAtomicRMWInIR`
- inline asm hooks such as `getConstraintType`, `getRegForInlineAsmConstraint`
- target hooks for FP immediates, addressing modes, store merging, vector actions, known bits, and demanded bits

**Important Symbols and Behavior**

DAG combine helpers include:

- `combine_CC`, `performBR_CCCombine`, `performSELECT_CCCombine`: canonicalize compare/branch/select patterns, including folding `setcc` into branch/select conditions and simplifying bit-test comparisons.
- `performINTRINSIC_WO_CHAINCombine`: lowers many LSX/LASX intrinsics to generic DAG ops like `ADD`, `SUB`, `MUL`, `SMAX`, `UMIN`, shifts, bit ops, FP ops, vector insert/extract, and target nodes.
- `legalizeIntrinsicImmArg`, `lowerVectorSplatImm`: validate immediate operands and emit errors for out-of-range intrinsic arguments.
- `lowerVectorBitClear`, `lowerVectorBitClearImm`, `lowerVectorBitSetImm`, `lowerVectorBitRevImm`: implement vector bit-manipulation intrinsics using generic DAG logic.
- `performVANDNCombine`: simplifies `LoongArchISD::VANDN`, including undef/zero/all-ones cases and transforms involving `NOT`.
- `performSINT_TO_FPCombine`: replaces eligible integer loads feeding integer-to-float conversion with FP loads to avoid integer-to-FP move instructions.
- `PromoteMaskArithmetic`: widens vector mask logic on LASX to avoid inefficient mixed-width mask code.
- `performVSELECTCombine`: recognizes rounded right-shift vector idioms and maps them to `LoongArchISD::VSRLR` / `VSRAR`.

Pseudo expansion helpers include:

- `insertDivByZeroTrap`: optionally inserts a `break 7` block after div/mod when `ZeroDivCheck` is enabled.
- `emitVecCondBranchPseudo`: expands vector zero/nonzero branch pseudos into condition-register tests plus CFG and PHI construction.
- `emitPseudoXVINSGR2VR`: expands LASX scalar-to-vector insertion pseudos.
- `emitPseudoCTPOP`: implements scalar popcount through LSX vector broadcast/count/pick.
- `emitPseudoVMSKCOND`: lowers vector mask condition pseudos and extracts mask bits into GPRs.
- `emitBuildPairF64Pseudo`, `emitSplitPairF64Pseudo`: materialize/split `f64` values through paired 32-bit moves.
- `emitSelectPseudo`: expands select pseudos into branch/PHI control flow and can group adjacent selects with identical conditions.

Calling convention code defines visible ABI register sets:

- `ArgGPRs`: `R4`-`R11`
- `PreserveNoneArgGPRs`: starts with `R23`-`R30`, then argument/temp GPRs
- `ArgFPR32s`, `ArgFPR64s`: `F0`-`F7`
- `ArgVRs`: `VR0`-`VR7`
- `ArgXRs`: `XR0`-`XR7`

Core ABI functions:

- `CC_LoongArch`: assigns arguments/returns across GPRs, FPRs, vector regs, stack slots, indirect passing, split values, soft-float cases, varargs alignment, and LA32D `f64` special handling.
- `CC_LoongArch_GHC`: assigns GHC STG registers and fails when exhausted.
- `LowerFormalArguments`: converts physical incoming locations to virtual registers/loads, handles vararg save areas.
- `LowerCall`: copies arguments to registers/stack, handles byval copies, tail call eligibility, call target flags, code model-specific call nodes, and return register unpacking.
- `LowerReturn`: copies return values to ABI registers and emits `LoongArchISD::RET`.

Atomic and memory hooks:

- `shouldInsertFencesForAtomic`: requests fences for LA32 loads/stores and selected LA64 operations.
- `emitExpandAtomicRMW`: custom-expands small-width `and/or/xor` atomic RMW using aligned word operations and bit masks.
- `shouldExpandAtomicRMWInIR`, `shouldExpandAtomicCmpXchgInIR`: choose `None`, `CmpXChg`, `MaskedIntrinsic`, or `CustomExpand` depending on operation, size, and subtarget features.
- `emitMaskedAtomicCmpXchgIntrinsic`, `emitMaskedAtomicRMWIntrinsic`: route masked atomics to LoongArch intrinsics and adjust values for GRLen.

Inline assembly support:

- Constraints handled include `f`, `q`, `l`, `I`, `J`, `K`, `k`, `ZB`, `ZC`, plus default `m`.
- Register constraints map to GPR, GPR-without-R0/R1, FPR32/FPR64, LSX128, and LASX256 classes where valid.
- Physical register names with `$r`, `$f`, `$vr`, `$xr` prefixes are normalized before lookup.

**Dependencies Visible in the Chunk**

The code depends heavily on LLVM CodeGen infrastructure:

- `SelectionDAG`, `SDNode`, `SDValue`, `SDLoc`
- `TargetLowering`, `DAGCombinerInfo`, `TargetLoweringOpt`
- `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`
- `CCState`, `CCValAssign`, `ISD::InputArg`, `ISD::OutputArg`
- `IRBuilder`, `AtomicRMWInst`, `AtomicCmpXchgInst`
- LoongArch target definitions: `LoongArchISD`, `LoongArch::`, `LoongArchSubtarget`, `LoongArchABI`, `LoongArchInstrInfo`, register classes, features like LSX/LASX/LAMCAS/UAL/FRECIPE

**Risks and Fragile Areas**

- Immediate validation emits diagnostics and returns `UNDEF`; callers must tolerate this path without assuming valid operands.
- Many combines require exact DAG shapes, one-use checks, legal-type checks, or post-legalization timing. Small legalization changes could silently disable optimizations.
- Pseudo expansion mutates CFG and PHIs directly. Incorrect successor transfer, kill flags, or call frame size propagation could break machine verifier assumptions.
- `emitSelectPseudo` groups multiple selects only under strict dependency and side-effect checks; missed conditions could produce wrong PHIs or reorder unsafe instructions.
- LA32D soft-float `f64` passing has custom split/register-stack behavior in argument, call, and return lowering. These paths must stay consistent.
- Atomic custom expansion relies on mask/shift construction and integer sizes. Width/sign-extension mistakes would be ABI-visible and concurrency-sensitive.
- Inline asm register-name normalization assumes specific `$`-prefixed LoongArch register spelling.

**Study Notes**

Read this chunk as the backend’s “policy layer” for LoongArch lowering: it decides when generic LLVM operations are kept generic, replaced by LoongArch target nodes, expanded into CFG, or assigned ABI locations.

The most important conceptual clusters are:

1. DAG combines for compare/select/vector idioms.
2. Intrinsic lowering for LSX/LASX operations.
3. Custom inserters that replace pseudos with real machine instructions or CFG.
4. ABI assignment and call/return lowering.
5. Atomic and inline-asm target hooks.

For debugging codegen, start from the visible dispatch functions: `PerformDAGCombine`, `EmitInstrWithCustomInserter`, `LowerCall`, `LowerFormalArguments`, and `LowerReturn`.

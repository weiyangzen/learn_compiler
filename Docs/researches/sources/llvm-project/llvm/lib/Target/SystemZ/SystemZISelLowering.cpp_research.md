# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp/chunk-c0af7a342b78-00001-of-00002_research.md` |
| 2 | 262144-444855 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp/chunk-c0af7a342b78-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c0af7a342b78-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp`

Partial view of LLVM’s SystemZ SelectionDAG lowering implementation. This chunk defines much of `SystemZTargetLowering` setup and many custom lowerings for SystemZ/z/Architecture code generation.

Purpose:
- Configures legal/custom/expanded DAG operations for SystemZ based on subtarget facilities: high-word, vector, vector enhancements 1/2/3, miscellaneous extensions, soft-float, z/OS XPLINK64, ELF.
- Lowers calling conventions, argument/result passing, varargs, tail calls, TLS/global addresses, inline asm constraints, comparisons, vector constants/shuffles, atomics, dynamic stack allocation, setjmp/longjmp, and many integer/vector arithmetic operations.
- Bridges LLVM generic ISD nodes and SystemZ-specific `SystemZISD::*` nodes used later by instruction selection.

Important symbols and configuration:
- `EnableIntArgExtCheck`: command-line flag for ABI checking of narrow integer argument extension, default disabled.
- `Comparison`: local struct carrying compare operands, strict-FP chain, compare opcode, integer compare flavor, valid CC mask, and true CC mask.
- `SystemZTargetLowering::SystemZTargetLowering`: central target-lowering constructor. Registers legal types/classes and operation actions for scalar integer, FP, vector, atomics, address lowering, varargs, intrinsics, strict FP, and DAG combines.
- `SystemZVectorConstantInfo`: analyzes 128-bit vector constants and chooses vector-generation forms such as byte masks, replicate immediate, or rotate-mask generation.
- Calling convention helpers:
  - `convertLocVTToValVT`
  - `convertValVTToLocVT`
  - `lowerI128ToGR128`
  - `lowerGR128ToI128`
  - `LowerFormalArguments`
  - `LowerCall`
  - `LowerReturn`
- z/OS/XPLINK helpers:
  - `getADAEntry`
  - `getzOSCalleeAndADA`
  - XPLINK-specific varargs and dynamic stack allocation paths.
- Compare lowering pipeline:
  - `getCmp`
  - `emitCmp`
  - `emitSETCC`
  - adjustment helpers for zero compares, subword memory-immediate compares, subtraction reuse, `FNEG`, `LTGFR`, truncating loads, test-under-mask, and i128 vector compares.
- Vector lowering:
  - `lowerVectorSETCC`
  - `getVectorCmp`
  - `GeneralShuffle`
  - `PermuteForms`
  - `buildVector`
  - `lowerBUILD_VECTOR`
  - `lowerVECTOR_SHUFFLE`
- Atomic lowering:
  - IR expansion policy functions
  - `lowerATOMIC_LOAD_OP`
  - `lowerATOMIC_LOAD_SUB`
  - `lowerATOMIC_CMP_SWAP`
  - `getTargetMMOFlags`
- Stack/runtime lowering:
  - `lowerDYNAMIC_STACKALLOC_ELF`
  - `lowerDYNAMIC_STACKALLOC_XPLINK`
  - `lowerSTACKSAVE`
  - `lowerSTACKRESTORE`
  - `emitEHSjLjSetJmp`
  - `emitEHSjLjLongJmp`

Dependencies:
- SystemZ backend headers: calling conventions, constant-pool values, machine-function info, target machine/subtarget/register/frame info.
- LLVM CodeGen infrastructure: `SelectionDAG`, `TargetLowering`, `CCState`, `MachineFunction`, `MachineInstrBuilder`, register classes, `MachineMemOperand`.
- LLVM IR constructs: globals, aliases, intrinsics, atomic instructions, function attributes.
- Generated calling convention include: `SystemZGenCallingConv.inc`.

Integration role:
- This is a core backend lowering file. It determines which LLVM DAG operations remain legal, which are expanded generically, and which become SystemZ-specific DAG nodes.
- It encodes ABI details for ELF and z/OS XPLINK64, including register assignment, stack slots, varargs save areas, ADA handling, return-address/frame-address behavior, and TLS access sequences.
- It feeds instruction selection by creating `SystemZISD::*` nodes with explicit condition-code masks, register-pair semantics, vector permute forms, and memory intrinsic nodes.

Risks and edge cases:
- ABI-sensitive paths are numerous: narrow integer extension, varargs register counts, right-justified stack args, XPLINK64 ADA/callee descriptors, and mixed pointer-size address-space casts.
- Strict FP handling is threaded through compare and vector compare lowering; non-strict optimizations such as `FNEG` reuse are deliberately avoided for strict comparisons.
- Atomic subword operations depend on word alignment, bit rotation, and compare-and-swap loops; incorrect shift/mask logic would be memory-model visible.
- i128 behavior varies sharply with vector legality and vector enhancement level, including special compare/select/arithmetic paths.
- Vector shuffle lowering is complex and pattern-driven; undef redistribution and zero-vector unpack preparation can affect correctness if byte masks are mishandled.
- z/OS and ELF paths diverge in call lowering, globals, TLS, varargs, stack allocation, exception registers, and return address registers.

Study notes:
- Start with the constructor to understand the backend’s legal/custom/expand matrix.
- Then trace `LowerCall`, `LowerFormalArguments`, and `LowerReturn` with `SystemZGenCallingConv.inc` nearby, since many later helpers assume those ABI assignments.
- For comparisons, read `getCmp` as the dispatcher and each `adjust*` helper as a peephole that reshapes operands before `emitCmp`.
- For vector work, `GeneralShuffle` and `PermuteForms` are the main map from generic shuffles/build-vectors to SystemZ vector instructions.
- For atomics, distinguish full-width native forms from subword CAS-loop lowering and i128 wrapper lowering.

### Chunk 2: `chunk-c0af7a342b78-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp`

This chunk implements a large part of SystemZ SelectionDAG lowering, DAG combining, known-bits reasoning, and custom MachineInstr insertion. It translates generic LLVM IR/DAG operations into SystemZ-specific DAG nodes, pseudo-instruction expansions, and target intrinsics.

Purpose and integration role:
- Provides custom lowering via `SystemZTargetLowering::LowerOperation`, including vector element insert/extract, vector extends, shifts/rotates, `FSHL`/`FSHR`, addrspace casts, floating-point conversions, atomics, f16 loads/stores, `IS_FPCLASS`, rounding mode reads, cycle counter reads, and vector reductions.
- Provides result replacement for illegal types through `LowerOperationWrapper`, especially 128-bit atomics, `f128`/`i128` bitcasts, and `f16` conversions.
- Provides target DAG combines through `PerformDAGCombine`, optimizing loads/stores, byte swaps, vector shuffles, condition-code masks, vector multiply patterns, FP extend/round pairs, scalarized vector division, and memory intrinsics.
- Provides `EmitInstrWithCustomInserter` expansion for many SystemZ pseudos into MachineBasicBlock control flow and real instructions.

Important symbols and behavior:
- Vector lowering:
  - `lowerINSERT_VECTOR_ELT`, `lowerEXTRACT_VECTOR_ELT` use direct vector ops for legal constant indices, otherwise bitcast through integer vector forms and GPR extraction/insertion.
  - `lowerSIGN_EXTEND_VECTOR_INREG` recognizes shuffle forms that can become unpack operations.
  - `lowerZERO_EXTEND_VECTOR_INREG` lowers to a shuffle with a zero vector.
  - `lowerShift` recognizes splat shift amounts and emits `SystemZISD::*_BY_SCALAR`.
  - `lowerFSHL` / `lowerFSHR` optimize constant `i128` funnel shifts using byte vector shuffles and, when available, vector-enhancements-2 double-bit shifts.
- Floating-point and f16:
  - `lowerFP_EXTEND`, `lower_FP_TO_INT`, `lower_INT_TO_FP` route unsupported `f16` and `i128` conversions through wrapper lowering or libcalls.
  - `lowerLoadF16` and `lowerStoreF16` implement f16 memory operations as integer loads/stores when vector support is absent.
  - `lowerGET_ROUNDING` reads FPC via `EFPC` and maps SystemZ rounding bits to `FLT_ROUNDS` values.
- Atomics and 128-bit handling:
  - `LowerOperationWrapper` lowers 128-bit atomic load/store/cmpxchg through `SystemZISD::ATOMIC_*_128`.
  - `expandBitCastI128ToF128` / `expandBitCastF128ToI128` handle partwise moves when `i128` is not legal.
  - `emitAtomicLoadBinary`, `emitAtomicLoadMinMax`, and `emitAtomicCmpSwapW` expand subword atomic pseudos into compare-and-swap loops.
- DAG combines:
  - `combineLOAD` / `combineSTORE` handle ptr32 address casts, split some 128-bit moves into two 64-bit loads/stores, combine byte-swapped load/store forms, and optimize replicated stores.
  - `combineBSWAP` forms SystemZ byte-reversed loads/stores and pushes bswap through vector insert/shuffle when useful.
  - `combineSELECT_CCMASK`, `combineBR_CCMASK`, `combineGET_CCMASK`, `combineCCMask`, and helpers simplify nested condition-code uses.
  - `combineShiftToMulAddHigh` recognizes vector multiply-add-high forms.
  - `combineMUL` detects even/odd widening vector multiplies.
- Custom insertion:
  - `emitSelect` batches compatible select pseudos into one branch plus PHIs.
  - `emitCondStore` uses store-on-condition instructions when available or emits branch-around-store control flow.
  - `emitMemMemWrapper` expands MVC/CLC/NC/OC/XC and memset pseudos, including loops and EXRL handling.
  - `emitStringWrapper` expands CLST/MVST/SRST loops.
  - `emitTransactionBegin` finalizes transactional-execution instructions and register clobbers.
  - `emitProbedAlloca` emits stack probing loops based on `stack-probe-size`.

Dependencies visible in the chunk:
- LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDNode`, `DAGCombinerInfo`, `KnownBits`, `LoadSDNode`, `StoreSDNode`, `AtomicSDNode`.
- SystemZ target definitions: `SystemZISD::*`, `SystemZ::*`, `SystemZMC::*`, register classes, subregisters, CC masks, instruction opcodes.
- Subtarget feature gates: `hasVector()`, `hasVectorEnhancements2()`, `hasVectorEnhancements3()`, `hasFPExtension()`, `hasLoadStoreOnCond()`, `isTargetELF()`.
- ABI/config checks: `EnableIntArgExtCheck`, `VerifyArgABICompliance`, `SYSTEMZAS::PTR32`, `stack-probe-size`.

Risks and sharp edges:
- Many transforms depend on exact opcode shapes, one-use checks, constant masks, and legal type assumptions; small upstream DAG-shape changes can silently disable optimizations.
- Condition-code combining is subtle: `combineCCMask` and `simplifyAssumingCCVal` reason about nested `SELECT_CCMASK`, `IPM`, `ICMP`, and `TM`; incorrect mask computation would miscompile branches/selects.
- 128-bit load/store splitting assumes simple normal memory operations and fixed high/low layout; endian/layout mistakes would be severe.
- Atomic pseudo expansion manually builds retry loops and live-in CC state; CFG or kill-flag mistakes can affect correctness after register allocation.
- f16 handling has separate vector and non-vector paths, with machine opcodes like `LEFR_16`/`LFER_16`; feature gating must stay aligned with instruction availability.
- `emitMemMemWrapper` has complex length/displacement handling and special memset behavior; off-by-one length adjustments are a key study point.

Study notes:
- Start with dispatch tables: `LowerOperation`, `PerformDAGCombine`, and `EmitInstrWithCustomInserter`; they map the visible helper functions to the compiler pipeline.
- Treat `SystemZISD` nodes as the bridge between target-independent DAG and final SystemZ instruction selection.
- Pay close attention to feature gates. Many optimizations are conditional on vector facilities or newer vector-enhancement levels.
- For ABI relevance, study `verifyNarrowIntegerArgs*`: ELF narrow integer args must carry `sext`, `zext`, or `noext` flags unless internal or checking is disabled.
- For backend correctness, the most sensitive regions are condition-code mask folding, atomic loop emission, 128-bit partwise moves, and memory-operation pseudo expansion.

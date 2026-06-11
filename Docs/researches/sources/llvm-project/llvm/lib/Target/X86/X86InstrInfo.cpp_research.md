# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp/chunk-ab242118fcca-00001-of-00002_research.md` |
| 2 | 262144-364596 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp/chunk-ab242118fcca-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ab242118fcca-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp`

Purpose: Implements much of LLVM’s X86 `TargetInstrInfo` behavior: instruction classification, rematerialization, branch analysis/insertion/removal, commuting, register copies, stack spills/reloads, pseudo expansion, immediate folding, compare optimization, and memory-operand folding.

Important symbols/configuration:
- `X86InstrInfo::X86InstrInfo` wires target-specific call-frame pseudos and return opcodes based on subtarget bitness.
- Hidden `cl::opt`s: `disable-spill-fusing`, `print-failed-fuse-candidates`, `remat-pic-stub-load`, `partial-reg-update-clearance`, `undef-reg-clearance`.
- APX/EGPR/NF/NDD support appears throughout: `hasEGPR`, `hasNF`, `hasNDD`, `hasNDDI`, `hasNDDM`, EVEX variants, `getNFVariant`, `getNonNDVariant`.
- Stack-slot recognition is split across opcode tables: `isFrameLoadOpcode`, `isFrameStoreOpcode`, `isFrameOperand`, `isLoadFromStackSlot*`, `isStoreToStackSlot*`.
- Condition helpers include `getCondFromMI`, `GetOppositeBranchCondition`, `getSwappedCondition`, `getX86ConditionCode`, `getCMovOpcode`, and VPCMP/VCMP immediate swapping helpers.
- Pseudo expansion is centralized in `expandPostRAPseudo`, covering zero/all-ones vector pseudos, `MOV32r0`, `RDFLAGS/WRFLAGS`, stack guard loads, no-VLX spill pseudos, AMX tile spill helpers, and dependency-breaking pseudo forms.
- Memory folding uses generated fold tables via `lookupFoldTable` / `lookupTwoAddrFoldTable` and custom paths in `foldMemoryOperandCustom`.

Dependencies:
- Heavily depends on generated files: `X86GenInstrInfo.inc` and `X86GenInstrMapping.inc`.
- Uses X86 backend helpers: `X86InstrBuilder.h`, `X86InstrFoldTables.h`, `X86MachineFunctionInfo`, `X86Subtarget`, `X86RegisterInfo`.
- Integrates with LLVM CodeGen infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, `LiveVariables`, `LiveIntervals`, `VirtRegMap`, `MachineFrameInfo`, `LivePhysRegs`, constant pools, and branch predicates.

Integration role:
- This file is a central policy layer between generic LLVM machine passes and X86-specific instruction encodings.
- Register allocation, peephole optimization, branch folding, if-conversion, spill/reload emission, rematerialization, post-RA pseudo expansion, and false-dependency breaking all call into these routines.
- ABI/binary-tooling relevance is high: it chooses exact opcodes, stack adjustments, CFI emission around push/pop materialization, relocation-sensitive transformations, tail-call forms, and address legality checks.

Risks:
- Many transforms are legality-sensitive around EFLAGS liveness. Examples include rematerializing flag-clobbering pseudos, removing redundant compares, converting ALU ops to LEA, and folding immediates into flag-setting ops.
- Relocation handling is explicitly guarded: TLS relocations may relax `ADD` to `LEA`, and APX relocation support controls NF conversion for memory add instructions.
- Subtarget feature checks are critical. Incorrect AVX/AVX512/VLX/EGPR/BWI/AMX assumptions can select unencodable or semantically wrong instructions.
- Memory folding must respect alignment, object size, stack realignment, partial-register updates, undef source dependencies, and special call/KCFI cases.
- The visible chunk ends mid-`foldMemoryOperandImpl`, so later handling of multi-operand frame-index folding is not available here.

Study notes:
- `convertToThreeAddress` is mostly about replacing two-address arithmetic with `LEA` when flags are dead, including special handling for 8/16-bit ops through temporary wider registers.
- `commuteInstructionImpl` is broader than swapping operands: many instructions require opcode changes or immediate rewrites, especially FMA3, VPTERNLOG, blends, compares, VPERMI2/VPERMT2, and conditional moves.
- `optimizeCompareInstr` is one of the densest routines. It can replace dead-result `SUB` with `CMP`, reuse earlier EFLAGS producers, update downstream condition codes, convert intervening flag-defining ops to NF variants, and add EFLAGS live-ins across predecessor chains.
- Spill/reload opcode selection is register-class and alignment driven, with special cases for mask registers, x87, FP16, AVX512 no-VLX extended registers, and AMX tiles.
- False dependency mitigation is split between detection (`hasPartialRegUpdate`, `hasUndefRegUpdate`) and insertion (`breakPartialRegDependency`), with subtarget-specific heuristics controlling when dependency-breaking instructions are wanted.

### Chunk 2: `chunk-ab242118fcca-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp`

This chunk implements late X86 `TargetInstrInfo` behavior around memory folding/unfolding, scheduling, execution-domain switching, reassociation, outlining, register clearing, and a small machine-combiner transform.

Purpose:
- Controls when register-memory forms may replace explicit loads, including scalar partial-register load safety.
- Splits folded memory operands back into load/op/store sequences for MachineInstr and SelectionDAG paths.
- Provides X86-specific scheduling, execution-domain, latency, reassociation, debug-value, outlining, and combiner hooks.

Important symbols:
- `isNonFoldablePartialRegisterLoad(...)`: rejects folding scalar loads like `MOVSSrm`, `MOVSDrm`, `VMOVSHZrm` into users that would read undefined upper bits. It contains large allowlists for scalar `SS`, `SD`, and `SH` users.
- `X86InstrInfo::foldMemoryOperandImpl(...)`: folds explicit loads or constant-zero/all-ones pseudo-loads into memory operands, with checks for masks, subregs, APX relocation compatibility, partial-register hazards, alignment, broadcasts, and constant-pool materialization.
- `foldMemoryBroadcast(...)`: folds broadcast loads via broadcast fold tables and may commute the instruction once.
- `extractLoadMMOs(...)` / `extractStoreMMOs(...)`: split combined load-store memory operands while preserving or cloning `MachineMemOperand` metadata.
- `unfoldMemoryOperand(...)`: expands folded memory instructions into explicit load/broadcast, register operation, and optional store forms.
- `getBroadcastOpcode(...)`: maps fold-table broadcast type plus register spill size to AVX512 broadcast opcodes.
- `areLoadsFromSameBasePtr(...)` and `shouldScheduleLoadsNear(...)`: recognize nearby loads from the same address base and decide scheduling affinity.
- `getExecutionDomainCustom(...)`, `setExecutionDomainCustom(...)`, `getExecutionDomain(...)`, `setExecutionDomain(...)`: switch SSE/AVX/AVX512 instructions between packed-single, packed-double, and integer execution domains using generated replaceable-instruction tables.
- `isHighLatencyDef(...)`: classifies div/sqrt/gather/scatter operations as high latency.
- `isAssociativeAndCommutative(...)`: enumerates integer/vector ops eligible for reassociation, with floating add/mul gated on `FmReassoc` and `FmNsz`.
- `describeLoadedValue(...)`: describes parameter values for debug info through `LEA`, immediate moves, register moves, zeroing XOR, and `MOVSX64rr32`.
- Machine outliner hooks: `getOutliningCandidateInfo`, `isFunctionSafeToOutlineFrom`, `getOutliningTypeImpl`, `buildOutlinedFrame`, `insertOutlinedCall`.
- `buildClearRegister(...)`: emits target-specific register zeroing for GPR, XMM/YMM/ZMM, and mask registers.
- `getMachineCombinerPatterns(...)` / `genAlternativeDpCodeSequence(...)`: replaces slow `VPDPWSSD*` with `VPMADDWD*` plus `VPADDD*` when the subtarget lacks fast dot-product support.
- `insertCodePrefetchInstr(...)`: emits `PREFETCHIT1` using RIP-relative global addressing.

Dependencies and configuration:
- Relies heavily on generated opcode/table data: `X86::...`, `X86II` flags, `X86FoldTableEntry`, `lookupFoldTable`, `lookupUnfoldTable`, `lookupBroadcastFoldTable`, `X86ReplaceableInstrs.def`, and `X86GenInstrInfo.inc`.
- Subtarget feature gates drive legality and opcode choice: `hasNDD`, `hasAVX512`, `hasVLX`, `hasBWI`, `hasDQI`, `hasAVX2`, `hasAVX`, `hasSSE1`, `hasMMX`, `hasFastDPWSSD`, `is64Bit`, `isUnalignedMem16Slow`.
- Global/config flags visible here include `NoFusing` and `X86EnableAPXForRelocation`.
- Uses core LLVM codegen APIs: `MachineFunction`, `MachineInstr`, `MachineOperand`, `MachineMemOperand`, `MachineRegisterInfo`, `LiveIntervals`, `VirtRegMap`, `SelectionDAG`, `MachineSDNode`, `TargetRegisterInfo`, `TargetSchedModel`, `MachineOutliner`.

Integration role:
- This is target-specific glue between generic LLVM machine optimizations and X86 encoding/legalization constraints.
- Memory folding/unfolding integrates with register allocation, instruction selection, peepholes, and scheduling.
- Execution-domain switching supports domain-fixing passes that reduce domain-crossing penalties without changing semantics.
- Reassociation and machine combiner hooks expose X86-safe algebraic transforms to generic optimization infrastructure.
- Outliner hooks define which X86 machine instruction sequences can be deduplicated into helper functions.
- Debug-value description helps preserve parameter location information through common X86 materialization instructions.

Risks:
- The partial-register folding allowlists are fragile: missing a scalar-safe opcode blocks optimization, but incorrectly allowing a vector-wide user can introduce undefined upper-lane behavior.
- Memory folding must preserve mask semantics; the same-mask check explicitly rejects cases where active destination elements could consume masked-off source elements.
- Subregister mismatch checks prevent silent load-width changes; relaxing them would be correctness-sensitive.
- Constant-pool folding is disabled for large code model and x86-32 PIC because address materialization may be invalid or unavailable at the fold point.
- Execution-domain rewriting depends on exact immediate-mask translation for blends; incorrect `AdjustBlendMask` use can alter lane selection.
- Outlining rejects stack-pointer, RIP, CFI, and red-zone-sensitive cases; these are ABI and unwind correctness constraints.
- `isHighLatencyDef` and opcode allowlists are manually maintained and likely need updates when new X86 opcodes are added.

Study notes:
- Start with the memory fold path: `foldMemoryOperandImpl` checks legality, builds address operands, then delegates to lower-level folding/fusing helpers.
- Compare MachineInstr and SelectionDAG `unfoldMemoryOperand` implementations; they perform the same conceptual split but preserve metadata differently.
- Treat opcode lists as semantic policy, not noise: each list encodes a legality boundary for folding, latency, scheduling, or reassociation.
- Pay attention to X86 memory operand layout: this code repeatedly assumes `X86::AddrNumOperands` and named indices like `AddrBaseReg`, `AddrDisp`, `AddrScaleAmt`, `AddrIndexReg`, `AddrSegmentReg`.
- For ABI/debug relevance, focus on `describeLoadedValue`, outliner safety checks, serializable target flags, and prefetch/global address construction.

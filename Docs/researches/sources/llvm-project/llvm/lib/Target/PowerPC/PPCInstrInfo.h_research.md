# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrInfo.h

Source group: `group-006551-484f985c5fc1`
Grouped report: `Docs/researches/groups/group-006551-484f985c5fc1_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrInfo.h`

Purpose: Declares `llvm::PPCInstrInfo`, the PowerPC target implementation of LLVM’s `TargetInstrInfo`. This header defines the target-facing instruction semantics and hooks used by codegen, scheduling, register allocation, branch folding, predication, compare optimization, spill/reload emission, post-RA pseudo expansion, and machine combiner transforms.

Important symbols/configuration:
- `ImmInstrInfo`: bitfield descriptor for converting register-form ops into immediate-form ops. Encodes signedness, multiple constraints, special `R0/X0` handling, commutativity, forwarded operand index, immediate operand index, replacement opcode, width/truncation, and whether the op is a sum.
- `LoadImmediateInfo`: compact description for replacing an instruction with a materialized immediate (`Imm`, `Is64Bit`, `SetCR`).
- `SpillOpcodeKey`: canonical index space for spill kinds; covers GPR/FPR/CR/vector/VSX/prefixed paired vectors/accumulators/DMR/SPE/paired G8. `SOK_LastOpcodeSpill` sizes the spill opcode tables.
- `PPCMachineCombinerPattern`: PowerPC-specific combiner patterns, mostly FMA reassociation and register-pressure-reduction cases.
- `Pwr8/Pwr9/Pwr10/Future{Load,Store}Opcodes` macros plus `StoreOpcodesForSpill` / `LoadOpcodesForSpill`: static per-subtarget opcode tables used to choose concrete spill/reload instructions. These tables are tightly coupled to `SpillOpcodeKey` ordering.
- Lightweight opcode-property helpers: `isXFormMemOp`, `isPrefixed`, `isSExt32To64`, `isZExt32To64`, `isMemriOp`, plus static flag classifiers `hasPCRelFlag`, `hasGOTFlag`, `hasTLSFlag`.
- Copy detection helper `isSameClassPhysRegCopy` hardcodes known copy-like opcodes across integer, FP, vector, CR, and SPE domains.

Dependencies:
- Includes generated instruction metadata via `PPCGenInstrInfo.inc` and relies on `PPC`, `PPCII`, and `PPCMCTargetDesc` opcode/flag definitions.
- Uses LLVM CodeGen types throughout: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `LiveVariables`, `ScheduleHazardRecognizer`, `InstrItineraryData`, `TargetSchedModel`, `LocationSize`, etc.
- Couples to `PPCSubtarget` and `PPCRegisterInfo`; the class stores both subtarget reference and register-info instance.

Integration role:
- Central PowerPC backend instruction policy class. It mediates between generic LLVM passes and PPC-specific lowering/optimization rules.
- Exposes spill/reload APIs (`storeRegToStackSlot`, `loadRegFromStackSlot`, `get{Store,Load}OpcodeForSpill`) and special no-update vector variants preserving memory element order.
- Implements branch and select formation (`analyzeBranch`, `insertBranch`, `removeBranch`, `canInsertSelect`, `insertSelect`), predication (`PredicateInstruction`, `SubsumesPredicate`, `ClobbersPredicate`), and copy emission (`copyPhysReg`).
- Provides instruction-combining/folding hooks: immediate folding, frame-offset folding, RLWINM combining, sign/zero-extension tracking, conversion to immediate forms, and replacement with `LI`.
- Supports scheduler and combiner infrastructure: hazard recognizers, latency queries, clustering/disjointness of memory ops, FMA reassociation generation/finalization, and register-pressure reduction decisions.
- Handles post-RA target cleanups: VSX memory pseudo expansion, other pseudo lowering, post-RA immediate materialization, compare optimization, and loop-analysis support for hardware-loop pipelining.

Risks / sharp edges:
- Spill opcode tables are positional macros indexed by `SpillOpcodeKey`; any enum reorder/addition without synchronized table edits will silently mis-map spills.
- Many optimizations depend on subtle operand-index conventions (`OpNoForForwarding`, `ImmOpNo`, special `R0/X0` semantics, truncation widths). Off-by-one or wrong-form assumptions here would miscompile.
- `Future*Opcodes` suggest forward-looking ISA support; callers must select the correct subtarget row via `getSpillTarget()` or risk emitting unsupported instructions.
- `isSameClassPhysRegCopy` is a fixed opcode list; missing new copy-like opcodes can degrade coalescing/copy analysis.
- The class surface mixes pre-RA and post-RA transforms; incorrect phase usage of helpers like `instrHasImmForm`, `getDefMIPostRA`, or pseudo expansion routines is a likely maintenance hazard.
- `hasPCRelFlag` / `hasGOTFlag` / `hasTLSFlag` are equality checks over enumerated flags, so new target flags require explicit updates here.

Study notes:
- Read this as the backend’s control surface rather than implementation detail: the header reveals which LLVM passes PPC customizes most heavily.
- The dominant themes are immediate-form folding, spill/reload specialization by micro-architecture generation, and FMA-chain reassociation through MachineCombiner.
- For follow-up study, the highest-value implementation targets are the methods around `convertToImmediateForm`, spill opcode selection, `getMachineCombinerPatterns` / `genAlternativeCodeSequence`, and post-RA pseudo expansion, since those encode most PPC-specific behavior exposed here.

# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCCTRLoops.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCCTRLoops.cpp`
- Purpose: pre-register-allocation MIR pass that resolves CTR-loop pseudos into either real CTR hardware loops or fallback decrement/compare loops.
- Important symbols/configuration: looks for `MTCTRloop`/`MTCTR8loop` in the loop preheader and `DecreaseCTRloop`/`DecreaseCTR8loop` in the loop body. `isCTRClobber` treats defs, reads, and calls as hazards depending on context. `expandCTRLoops` rewrites the decrement user branch into `BDNZ`/`BDZ`; `expandNormalLoops` synthesizes a PHI, `addi -1`, compare, and CR copy.
- Integration role: bridges the earlier hardware-loop formation and later normal instruction selection/register allocation. It also resets the machine-function `NoPHIs` property when falling back, because it creates a new loop-header PHI.
- Dependencies: `MachineLoopInfo`, `PPCInstrInfo`, `PPCSubtarget`, `MachineRegisterInfo`.
- Risks: only stride-1 loops are supported; there must be a loop preheader; CTR live-ins or any CTR reader/clobber inside the protected region force fallback. `DecreaseCTRloop` is assumed to have exactly one use when converting to `BDNZ`/`BDZ`.
- Study notes: read `processLoop` first; it contains the entire legality story and explains why this pass must run before register allocation.

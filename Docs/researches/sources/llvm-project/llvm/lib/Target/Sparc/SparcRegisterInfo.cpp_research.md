# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.cpp`
Purpose: implements SPARC register reservation, preserved-register masks, pointer register class selection, and frame-index elimination.

Important symbols/configuration: `ReserveAppRegisters` CLI flag optionally reserves `%g2-%g4`; constructor sets return-address register to `SP::O7` and caches `Is64Bit`. `getReservedRegs` reserves fixed ABI and special registers, pair aliases, non-V9 unaliased doubles, all `ASR1-ASR31`, and any subtarget-reserved registers. `eliminateFrameIndex` rewrites frame indices with small-immediate direct offsets or long-immediate sequences via reserved `%g1`; it also splits `STQFri`/`LDQFri` into paired `STDFri`/`LDDFri` when V9 hard-quad support is absent.

Dependencies/integration: depends on `SparcSubtarget`, `SparcFrameLowering`, generated register info, `TargetInstrInfo`, and helper immediate transforms like `HI22`, `LO10`, `HIX22`, `LOX10`. The frame rewrite logic assumes memory operands use `[base + simm13]` form.

Risks: `%g1` is globally reserved as a scratch workaround, which reduces allocatable registers and can become a hidden backend constraint. Long-offset materialization has separate positive/negative paths and typo-prone semantics; note the comment misspells “nonnegative” but logic is the real concern. The quad-float split path mutates the original instruction in place and depends on exact operand numbering/opcodes.

Study notes: `replaceFI` is the key routine. Read it together with SPARC simm13 limits and the register reservation policy to understand why `%g1` is unavailable.

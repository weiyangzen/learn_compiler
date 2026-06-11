# Research: sources/llvm-project/llvm/lib/Target/X86/X86LoadValueInjectionRetHardening.cpp

Source group: `group-006626-3189ce9d0005`
Grouped report: `Docs/researches/groups/group-006626-3189ce9d0005_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86LoadValueInjectionRetHardening.cpp`

- Purpose: machine pass for LVI return hardening. It replaces `RET64` with a fenced indirect jump sequence when a dead caller-saved scratch register is available.
- Important symbols: `runX86LoadValueInjectionRetHardening()` is the core routine. It uses `findDeadCallerSavedReg()` to choose a scratch GPR, then emits `POP64r`, `LFENCE`, and `JMP64r`; the inserted `POP64r` gets `MachineInstr::FrameDestroy`.
- Fallback behavior: if no scratch register is available, it emits `LFENCE` and `SHL64mi [RSP], 0` instead of deleting the return. That preserves the original `RET64` but forces a fenced stack memory access to validate the return slot/page.
- Dependencies: `X86InstrBuilder.h` for `addRegOffset`, `X86Subtarget` for feature gating, and standard machine IR building utilities.
- Integration role: enabled only when `useLVIControlFlowIntegrity()` is on and the subtarget is 64-bit. Both legacy and new PM entry points are present and preserve CFG analyses.
- Risks: the implementation only matches `X86::RET64` in visible code, so any other return-like opcodes would not be hardened here. The loop breaks after handling the first matching return in a block, which is likely fine for canonical MIR but is still a structural assumption.
- Study notes: the comment describes a pure replacement sequence, but the fallback path is slightly different: it inserts hardening before the existing return rather than replacing it with `jmp *reg`.

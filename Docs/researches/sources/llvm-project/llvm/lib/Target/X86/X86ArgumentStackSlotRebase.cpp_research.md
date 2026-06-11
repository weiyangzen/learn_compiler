# Research: sources/llvm-project/llvm/lib/Target/X86/X86ArgumentStackSlotRebase.cpp

Source group: `group-006613-8a1dfdfa3855`
Grouped report: `Docs/researches/groups/group-006613-8a1dfdfa3855_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ArgumentStackSlotRebase.cpp`
- Purpose: machine-function pass that rewrites frame-index references to stack-passed arguments to use a dedicated virtual “argument base” register when the real base pointer may be clobbered by inline asm.
- Important symbols: legacy pass `X86ArgumentStackSlotLegacy`, helper `getArgBaseReg`, core transform `argumentStackSlotRebase`, and new-PM `X86ArgumentStackSlotPass::run`.
- Dependencies/config: depends on `X86RegisterInfo`, `X86Subtarget`, `X86MachineFunctionInfo`, `MachineFrameInfo`, and `eliminateFrameIndex`; gated to non-`naked`, Linux+ELF, base-pointer-using, non-x32 functions, and only when inline asm clobbers the physical base register.
- Integration role: preserves correct addressing of fixed stack arguments after base-pointer rebasing in functions where inline asm makes the normal base register unsafe.
- Risks/study notes: scope is intentionally narrow; many calling conventions are unsupported, 32-bit `regcall` is explicitly unhandled, debug instructions are skipped, and it relies on a pseudo `PLEA32r/PLEA64r` plus later register allocation/expansion behavior.

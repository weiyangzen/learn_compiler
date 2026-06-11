# Research: sources/llvm-project/llvm/test/MC/X86/x86_nop.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_nop.s`
This is a simpler NOP/alignment policy test than `x86_long_nop.s`. It shows that generic older i686-class CPUs get seven single-byte NOPs for `.align 8`, while CPUs like `core2` and `slm` emit a single 7-byte `nopl`. Integration role: baseline alignment-padding strategy selection. Study note: it is useful as the minimal reproduction for “why did alignment emit long NOPs here?”

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/int-to-fpu-forwarding-3.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/int-to-fpu-forwarding-3.s`
Adds a real integer producer before two `pinsrw` consumers, forcing `llvm-mca` to model the forwarding/dependency chain from `addl %eax,%eax` into successive XMM lane inserts. Risk is misreading this as a width test; it is primarily about dependency timing, visible in the timeline and wait-time assertions.

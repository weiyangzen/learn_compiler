# Research: sources/llvm-project/llvm/test/MC/ARM/subtarget-nop.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/subtarget-nop.s`
Object/disassembly test that `nop` and alignment padding depend on selected `.arch`. `armv6` and `armv4t` use `mov r0, r0`, while `armv7-a` uses architectural `nop`, including for padding inserted by `.p2align`. Integration role is subtarget-sensitive pseudo-instruction lowering.

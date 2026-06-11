# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-cb-thumbfunc.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-cb-thumbfunc.s`
Object/disassembly test showing `cbnz r0, label4` targets a `.thumb_func` symbol correctly, producing `imm = #0` to address `0x4 <label4>`. The interesting dependency is symbol Thumb-state metadata rather than encoding shape. It is a tiny but targeted control-flow-symbol test.

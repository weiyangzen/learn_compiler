# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-global.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-global.s`
Object test proving a same-file PC-relative computation to global `bar` is fully resolved, producing no relocations. The visible mechanism is `ldr r0, .LCPI` followed by `add r0, pc` and a constant `.long bar-(.LPC0_1+4)` whose value should already include Thumb-state oddness. Integration-wise this guards against unnecessary `R_ARM_REL32` emission.

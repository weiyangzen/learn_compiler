# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/hexagon-eflags.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/hexagon-eflags.yaml`
Purpose: checks Hexagon `e_flags` decoding where machine-generation flags imply matching ISA flags. Important cases are `EF_HEXAGON_MACH_V68/V71T/V91/V93` and expected paired `EF_HEXAGON_ISA_*`; risk is incomplete composite-flag expansion.

# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-vis.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-vis.s`
Purpose: very broad VIS1 extension coverage under `+vis`. It includes packed arithmetic, pack/unpack/expand, multiply helpers, alignment ops, FP logical ops, compares, `edge*`, `pdist`, `array*`, and `shutdown`; risk is the sheer opcode surface, where many instructions differ only by small sub-op fields.

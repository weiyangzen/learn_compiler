# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-vis3.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-vis3.s`
Purpose: VIS3 incremental coverage for integer, FP, conversion, and alias opcodes. It checks `addxc/addxccc`, `cmask*`, half add/sub, logical compare ops, negated arithmetic, FP lane shifts, `lzcnt`/`lzd`, move-int/FP transfer helpers, `pdistn`, and multiply-high ops; risk is that multiple semantic families are grouped under one feature gate.

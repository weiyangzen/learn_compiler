# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-lzcnt.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-lzcnt.s`
Compact lzcnt regression for 16/32/64-bit reg and mem forms. It checks uniform 1-uOp register execution, 2-uOp memory execution, and sole compute pressure on `SPRPort01`, mirroring the popcnt/tzcnt family. Study note: together with nearby count-instruction tests, this file helps catch accidental divergence between architecturally similar bit-scan/count ops.

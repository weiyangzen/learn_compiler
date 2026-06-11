# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-popcnt.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-popcnt.s`
Simple popcnt family coverage for 16/32/64-bit reg and mem forms. The file locks in uniform 1-uOp register cost, 2-uOp memory cost, 3-cycle latency, and execution on `SPRPort01`, with standard load-port additions for memory operands. Study note: it is structurally parallel to `lzcnt.s`, which makes pairwise comparison useful during scheduler work.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-movbe.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-movbe.s`
- Purpose/integration: validates endian-swapping memory transfers `movbe` for 16/32/64-bit load and store forms; stores are heavier than loads, 64-bit store is the largest at 4 uOps, and port usage mixes load/store resources with compute ports due to byte-swap work.
- Risks/study notes: width materially changes both uOp count and throughput here, unlike plain `mov`; this makes the file a good check that backend lowering does not collapse `movbe` into generic memory-move modeling.

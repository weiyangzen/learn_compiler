# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-rdseed.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-rdseed.s`
- Purpose: parallel to `rdrand`, but for `rdseed`.
- Important symbols/config: identical expected metrics to `rdrand`: 1 uOp, latency 100, throughput 0.25, `U` side-effect marker.
- Dependencies/integration: validates the separate opcode while reusing the same special-instruction modeling path.
- Risks/study notes: because the numbers match `rdrand`, this file mostly catches accidental omission or metadata drift for `rdseed`.

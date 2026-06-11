# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-f16c.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-f16c.s`
- Purpose: tests half-precision convert instructions for Znver1 MCA.
- Important symbols/configuration: covers `vcvtph2ps` and `vcvtps2ph` in XMM/YMM and memory/store variants; all checks show latency `100`.
- Dependencies/integration role: ensures F16C mnemonics are recognized and attached to the intended Znver1 scheduling entries.
- Risks: zero resource pressure plus `100` latency indicates placeholder or unsupported-detail modeling, so this file is weak as a performance oracle.
- Study notes: the interesting distinction retained is only load/store flagging; execution cost is otherwise treated uniformly across widths and directions.

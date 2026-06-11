# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-movbe.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-movbe.s`
- Purpose: tests byte-swap memory move instruction `movbe` for 16/32/64-bit load and store forms.
- Important symbols/config: each size gets both store and load variants; checks both `MayLoad` and `MayStore` classification as appropriate.
- Dependencies/integration: validates combined memory+endian-conversion scheduler entries on Znver2 and confirms consistent ALU+AGU accounting.
- Notable visible behavior: all forms are `1` uOp, latency `5`, throughput `0.33`; every instruction consumes both AGU and ALU capacity in the resource table.
- Risks/study notes: compact file with good signal; because load/store and byte-swap are fused in one row, any backend refactor around `movbe` lowering could change these checks.

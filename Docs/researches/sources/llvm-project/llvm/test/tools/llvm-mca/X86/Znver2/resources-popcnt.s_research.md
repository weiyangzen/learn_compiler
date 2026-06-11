# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-popcnt.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-popcnt.s`
- Purpose: tests `popcnt` for 16/32/64-bit register and memory-source forms.
- Important symbols/config: simple paired rows similar to `lzcnt`; output canonicalizes to `popcntw/popcntl/popcntq`.
- Dependencies/integration: checks scalar population-count scheduling entries and folded-load behavior for Znver2.
- Notable visible behavior: register forms are `1` uOp, latency `1`, throughput `0.25`; memory forms are `2` uOps, latency `5`, throughput `0.33`, with AGU and ALU usage identical to `lzcnt`.
- Risks/study notes: good comparison point against `lzcnt`; no flag/semantic validation, only scheduling metadata.

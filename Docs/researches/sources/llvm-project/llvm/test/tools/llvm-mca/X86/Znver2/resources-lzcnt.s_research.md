# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-lzcnt.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-lzcnt.s`
- Purpose: checks Znver2 modeling for `lzcnt` in 16/32/64-bit register and memory-source forms.
- Important symbols/config: simple paired register/load rows; output uses canonical `lzcntw/lzcntl/lzcntq`.
- Dependencies/integration: validates the backend’s scalar bit-count scheduling entry and its interaction with load folding.
- Notable visible behavior: register forms are `1` uOp, latency `1`, throughput `0.25`; memory forms are `2` uOps, latency `5`, throughput `0.33`, with AGU plus ALU pressure.
- Risks/study notes: structurally mirrors `popcnt`, so differences between the two files would likely signal an unintended model split.

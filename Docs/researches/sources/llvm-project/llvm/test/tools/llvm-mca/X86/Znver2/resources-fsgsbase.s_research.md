# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-fsgsbase.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-fsgsbase.s`
- Purpose: validates `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` instruction-table entries.
- Important symbols/config: covers 32-bit and 64-bit operand sizes; every instruction is marked side-effecting and, in this model, both load/store-like.
- Dependencies/integration: checks that privileged/system-segment-base instructions are recognized by `llvm-mca` for Znver2 and carry special metadata rather than normal ALU resource usage.
- Notable visible behavior: all forms are `1` uOp, latency `100`, throughput `0.25`, with no explicit resource pressure.
- Risks/study notes: the memory flags plus blank resources indicate abstract handling rather than pipeline-accurate modeling; this is best read as metadata coverage.

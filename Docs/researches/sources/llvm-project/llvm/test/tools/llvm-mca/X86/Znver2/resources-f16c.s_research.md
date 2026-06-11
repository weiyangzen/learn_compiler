# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-f16c.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-f16c.s`
- Purpose: tests F16C conversion instructions `vcvtph2ps` and `vcvtps2ph` for XMM/YMM and register/memory/store variants.
- Important symbols/config: includes immediate rounding-control operand for `vcvtps2ph`; checks both load and store classification.
- Dependencies/integration: ensures `llvm-mca` recognizes F16C encodings on Znver2 and emits stable instruction-table rows even for ops with opaque timing.
- Notable visible behavior: every listed instruction is modeled as `1` uOp, throughput `0.25`, and latency `100`; resource pressure tables are entirely blank.
- Risks/study notes: the all-`100` latency pattern strongly suggests placeholder/unknown modeling; useful mainly as a regression guard for existence and operand classification, not microarchitectural fidelity.

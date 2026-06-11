# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-pclmul.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-pclmul.s`
- Purpose: checks `pclmulqdq` register and memory-source forms on Znver2.
- Important symbols/config: immediate selector `$11` is fixed in both cases; output retains the same mnemonic.
- Dependencies/integration: validates crypto-related polynomial-multiply instruction recognition and its scheduling row in `llvm-mca`.
- Notable visible behavior: both forms are `1` uOp, throughput `0.25`, latency `100`, with no explicit resource pressure.
- Risks/study notes: as with other crypto/convert files, `100` latency suggests placeholder or intentionally coarse modeling; this test is better for stability than for performance truth.

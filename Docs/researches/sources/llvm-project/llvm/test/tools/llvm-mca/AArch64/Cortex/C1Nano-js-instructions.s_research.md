# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-js-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-js-instructions.s`
- Purpose: minimal regression for the JavaScript conversion instruction `fjcvtzs` on C1 Nano.
- Configuration: RUN reads `../Inputs/js-instructions.s` with `-instruction-tables`.
- Important symbols: only one opcode is covered; it is modeled as `1` uOp, `Latency 4`, `RThroughput 1.00`, using `C1NanoUnitVALU0/1` equally.
- Integration role: acts as a smoke test that the FEAT_JSCVT instruction is recognized and mapped to a non-default scheduling profile for this CPU.
- Risks: extremely narrow coverage; a single-opcode file will not catch broader JS-conversion extension regressions beyond this mnemonic.
- Study notes: compared with many other vector/FP-style instructions in this subset, `fjcvtzs` has worse throughput (`1.00` reciprocal) despite using the same VALU pair.

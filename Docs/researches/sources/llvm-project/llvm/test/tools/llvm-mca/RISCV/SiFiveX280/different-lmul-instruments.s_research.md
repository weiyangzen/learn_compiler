# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/different-lmul-instruments.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/different-lmul-instruments.s`
- Purpose: proves LLVM-MCA comment instrumentation can override LMUL mid-stream on SiFive X280.
- Important symbols/config: `# LLVM-MCA-RISCV-LMUL M1` then `M8`; same `vadd.vv` is expected to change throughput from `2.00` to `16.00`.
- Dependencies/integration: depends on comment parser inside `llvm-mca`, timeline mode, and X280 vector resource model (`VLEN512SiFive7VA`, `VCQ`).
- Risks/study notes: this is a parser-plus-model integration test; if comments stop mutating analysis state, the second `vadd` will collapse to the wrong cost.

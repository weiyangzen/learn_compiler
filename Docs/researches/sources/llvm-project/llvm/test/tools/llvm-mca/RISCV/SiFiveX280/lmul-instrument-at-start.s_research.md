# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-at-start.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-at-start.s`
- Purpose: minimal happy-path LMUL instrumentation test at file start.
- Important symbols/config: `vsetvli` followed by `# LLVM-MCA-RISCV-LMUL M1`; `vadd.vv` checks `RThroughput 2.00`.
- Dependencies/integration: exercises parser state before first instrumented instruction and normal timeline/resource output.
- Risks/study notes: simplest baseline for LMUL comments; if this fails, more complex region/mid-stream tests are secondary.

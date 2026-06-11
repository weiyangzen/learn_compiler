# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-in-region.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-in-region.s`
- Purpose: ensures LMUL instrumentation works inside named `LLVM-MCA-BEGIN/END` regions.
- Important symbols/config: region `foo` encloses `vsetvli`, LMUL comment, `vadd`; checks only the region report.
- Dependencies/integration: parser for both region markers and RISCV-LMUL markers.
- Risks/study notes: this guards against comment-state leaks or region slicing bugs when instrument comments live inside a selected code region.

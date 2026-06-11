# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR4_5-FPU.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR4_5-FPU.s`
- Purpose: exercises SCR4 and SCR5 scalar floating-point pipelines with timeline output enabled.
- Important symbols/config: mixed `fadd`, `fmul`, `fmadd`, `fdiv` in both single and double precision, repeated twice. Checks include resource pressure, timeline view, and average wait times.
- Dependencies/integration: relies on FPU/FDU split resources (`SCR*FPU` for add/mul/fma, `SCR*FDU` for div) and the `--timeline` output format.
- Risks/study notes: adds/muls/fmadds are low-latency and issue cleanly; `fdiv.s` and especially `fdiv.d` dominate total cycles and FDU pressure (`46.00` total on resource slot 3). Zero queue wait across the timeline means the test is mostly validating execution occupancy, not contention from front-end limits.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-FPALU_S.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-FPALU_S.s`
- Purpose: single-precision companion to the SCR7 FPALU double test.
- Important symbols/config: same instruction shape as the `.d` file but using `.s` forms; expected resource usage is identical except for lower divide cost.
- Dependencies/integration: depends on the same SCR7 FPU resource taxonomy; useful for proving precision-specific timing differences are encoded without changing unit selection.
- Risks/study notes: `fdiv.s` is much cheaper than `fdiv.d` (`16` latency / `15.00` throughput vs `30`/`29.00`). Because the rest of the instruction set matches the double test closely, this file is a good diff point when auditing precision-dependent scheduler rules.

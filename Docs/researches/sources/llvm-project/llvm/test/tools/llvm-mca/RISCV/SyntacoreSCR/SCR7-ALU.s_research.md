# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-ALU.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-ALU.s`
- Purpose: integer ALU/mul/div scheduler test for the newer `syntacore-scr7` core.
- Important symbols/config: same dependency chain style as the SCR3/4/5 ALU test, but with `Dispatch Width: 2` and a different resource layout (`SCR7_ALU_DIV_IS`, `SCR7_ALU_MUL_IS`, `SCR7_DIV`, `SCR7_MUL`).
- Dependencies/integration: verifies that SCR7 splits issue-stage bookkeeping from execution resources, unlike the older cores’ flatter resource naming.
- Risks/study notes: `div` is very expensive here (`35` latency, `35.00` throughput), driving total cycles to 77. Resource-by-instruction checks intentionally show adds consuming issue resources unevenly across `ALU_DIV_IS` and `ALU_MUL_IS`, so this file can catch mapping regressions in the issue model, not just execution latencies.

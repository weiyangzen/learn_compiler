# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-FPALU_D.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-FPALU_D.s`
- Purpose: SCR7 double-precision floating-point scheduler test with mixed add/mul/fma/div.
- Important symbols/config: two `fmul.d` groups feed several `fadd.d` ops, then `fmadd.d` and `fdiv.d`; checks cover `SCR7_FALU`, `SCR7_FMA`, `SCR7_FDIVSQRT`, and shared `SCR7_FPU_IS`.
- Dependencies/integration: validates the separation between issue bandwidth (`FPU_IS`) and specialized execution units (`FALU`, `FMA`, `FDIVSQRT`).
- Risks/study notes: `fdiv.d` is the dominant bottleneck at `30` latency / `29.00` throughput, while all non-div FP ops stay at throughput `1.00`. Resource totals show each FP op still consumes `FPU_IS`, so regressions could come from either front-end issue mapping or backend unit mapping.

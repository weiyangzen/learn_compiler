# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-rdseed.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-rdseed.s`
- Purpose: Goldmont regression for `rdseed`, parallel to the `rdrand` test.
- Important configuration: despite living under `SLM`, `RUN` uses `-mcpu=goldmont`.
- Important symbols/data: all widths are modeled exactly like `rdrand`: `1` uOp, latency `100`, throughput `1.00`, side-effecting, using `SLM_FPC_RSV0`.
- Dependencies: `llvm-mca` Goldmont scheduling tables for RDSEED.
- Integration role: keeps entropy-generation instructions consistently modeled across size variants and small-core Intel CPUs.
- Risks/study notes: directory naming can mislead; the authoritative target here is the `RUN` line, not the folder name.

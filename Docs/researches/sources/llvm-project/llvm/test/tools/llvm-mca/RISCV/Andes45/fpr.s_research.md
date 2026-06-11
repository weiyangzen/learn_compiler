# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/fpr.s

Source group: `group-007066-c73bdaf16d42`
Grouped report: `Docs/researches/groups/group-007066-c73bdaf16d42_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/fpr.s`
- Purpose: text/timeline test for floating-point execution resources on `andes-nx45` RISC-V, focusing on distinct FP functional units.
- Important symbols/configuration: `-mtriple=riscv64 -mcpu=andes-nx45 -timeline -iterations=1`. Instruction groups are annotated in comments: shared-dispatch example (`fadd.s` + `fdiv.s`), `FMAC`, `FDIV`, `FMV`, and `FMISC`. Checked resources include `Andes45FDIV`, `Andes45FMAC`, `Andes45FMISC`, and `Andes45FMV`.
- Dependencies: depends on the Andes45 scheduling model in the RISC-V backend and MCA timeline output. `FileCheck` verifies instruction latencies/throughputs, resource pressure, a detailed timeline, and average wait times.
- Integration role: validates that the backend distinguishes floating-point instruction classes correctly and schedules them onto the expected specialized units with the expected long latencies for `fdiv.s` and `fsqrt.s`.
- Risks: the test is tightly coupled to exact unit assignment and timeline rendering; small scheduler tweaks or formatting changes could invalidate many lines. The “same cycle if different functional units are used” claim is only evidenced by observed timeline/throughput here.
- Study notes: strong example for reading MCA’s timeline syntax because the instruction set is small and the functional-unit partitioning is explicit in comments and resource totals.

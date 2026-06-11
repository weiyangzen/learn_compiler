# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/fp.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/fp.s`
- Purpose: scalar floating-point scheduler test for `tt-ascalon-x`.
- Important symbols/config: covers min/max, fused multiply-add/sub, multiply, divide, and sqrt in both single and double precision; uses `-mcpu=tt-ascalon-x`.
- Dependencies/integration: depends on the Ascalon split FP resources `AscalonFPA` and `AscalonFPB`. Divides and square roots occupy one lane for long windows, while simpler ops alternate between the two.
- Risks/study notes: `fdiv.d`/`fsqrt.d` are the slowest ops at `12` latency / `6.00` throughput; resource totals are heavily concentrated in FP lanes and ignore other units. This is a scheduler-only test, so no coverage for FP-to-int moves or load/store interaction.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/latency-instrument.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/latency-instrument.s`
- Purpose: tests generic `LLVM-MCA-LATENCY` comment instrumentation independent of RVV.
- Important symbols/config: `# LLVM-MCA-LATENCY 20` before `add a0, a0, a0`; instruction info remains normal (`Latency 3`) but timeline total cycles become 21, showing injected execution delay.
- Dependencies/integration: parser/instrumentation layer plus timeline rendering.
- Risks/study notes: useful to distinguish architectural latency tables from synthetic timeline delay; backend instruction data should not be edited to satisfy this test.

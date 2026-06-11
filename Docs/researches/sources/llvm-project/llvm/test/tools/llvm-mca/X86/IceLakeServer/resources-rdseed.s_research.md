# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-rdseed.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-rdseed.s`
Purpose: same style regression for `rdseed`. Important symbols/config: 16/32/64-bit destination forms, all with side effects, 100-cycle latency, 0.25 throughput, and the same resource split as `rdrand`. Dependencies/integration: keeps RDSEED distinct and explicitly modeled in the scheduler tables. Risks/study notes: because the checks are numerically identical to `rdrand`, this file mostly guards mnemonic coverage and prevents accidental omission of RDSEED from long-latency special-op handling.

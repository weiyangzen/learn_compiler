# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-bmi2.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-bmi2.s`
Purpose: BMI2 regression covering bit deposit/extract, shifts, rotates, and `mulx`. Important symbols/config: `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, `shrx` in 32/64-bit reg/mem forms. Dependencies/integration: validates a wide spread of integer scheduler entries; notable assertions include expensive `mulx` (3-5 uOps, 4-9 cycles), `pdep`/`pext` at 3-cycle latency and 1.00 throughput, and lighter 1-cycle shift/rotate families. Risks/study notes: `mulxl` and `mulxq` differ materially in uOp count/resource mix, so the file is specifically valuable for catching operand-size regressions rather than just memory-load accounting.

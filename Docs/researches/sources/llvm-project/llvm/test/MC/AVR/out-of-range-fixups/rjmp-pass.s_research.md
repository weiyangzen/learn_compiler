# Research: sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/rjmp-pass.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/rjmp-pass.s`
Verifies `rjmp foo+4095` still emits `R_AVR_13_PCREL`. Study note: MC is expected to preserve relocatable intent even when final range may exceed architectural limits.

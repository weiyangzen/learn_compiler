# Research: sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/lds-pass.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/lds-pass.s`
Checks that `lds r2, foo+65535` emits `R_AVR_16`. This is relocation plumbing for wide address operands.

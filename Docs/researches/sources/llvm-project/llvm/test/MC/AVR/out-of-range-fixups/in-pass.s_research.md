# Research: sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/in-pass.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/in-pass.s`
Confirms `in r3, foo+63` yields `R_AVR_PORT6`. It specifically tests symbolic port relocations beyond immediate evaluation range.

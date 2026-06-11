# Research: sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/call-pass.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/call-pass.s`
Uses `jmp foo+8388607` and expects `R_AVR_CALL`, showing even extreme values stay relocatable. Main risk studied here is encoder/linker split responsibility for range enforcement.

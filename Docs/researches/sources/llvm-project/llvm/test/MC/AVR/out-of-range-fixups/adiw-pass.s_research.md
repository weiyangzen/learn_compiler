# Research: sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/adiw-pass.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/out-of-range-fixups/adiw-pass.s`
Asserts that out-of-range `adiw` immediates still produce relocation `R_AVR_6_ADIW` instead of immediate rejection. Integration role is “pass-through relocation” behavior for linker-resolved expressions.

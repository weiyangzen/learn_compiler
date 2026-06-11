# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/multiple-symbols.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/multiple-symbols.s`
Purpose: comprehensive test for `--disassemble-symbols` and `--show-all-symbols` with multiple same-address symbols and ARM/Thumb mapping symbols. Important symbols are `aaaa/bbbb` on Arm, `cccc/dddd` on Thumb, plus implicit `$a/$t` mapping symbols. Integration role is disassembly-range selection, symbol heading selection, and mixed-mode decoding together; risk is interplay between filtering and mapping-symbol handling.

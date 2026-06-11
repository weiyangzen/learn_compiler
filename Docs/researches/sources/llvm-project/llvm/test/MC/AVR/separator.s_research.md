# Research: sources/llvm-project/llvm/test/MC/AVR/separator.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/separator.s`
Tests AVR parser support for `$` as an instruction separator, effectively newline-equivalent. Risk is tokenization ambiguity with targets where `$` has other meaning.

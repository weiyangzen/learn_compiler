# Research: sources/llvm-project/llvm/test/MC/AVR/inst-ldd.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-ldd.s`
Tests displaced loads `ldd` from `Y+q` and `Z+q`, plus symbolic displacement `Z+foo`. It exercises 6-bit displacement packing and symbolic fixup handling; risk is operand-class ambiguity between displacement expressions and labels.

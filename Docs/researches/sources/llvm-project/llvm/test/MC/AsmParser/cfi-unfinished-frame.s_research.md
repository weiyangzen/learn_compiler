# Research: sources/llvm-project/llvm/test/MC/AsmParser/cfi-unfinished-frame.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/cfi-unfinished-frame.s`
Negative test requiring an “Unfinished frame” diagnostic when `.cfi_startproc` lacks a matching end. This guards frame-state cleanup at EOF.

# Research: sources/llvm-project/llvm/test/MC/AsmParser/token.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/token.s`
Negative tokenization test on AArch64 requiring `{insn}` at statement start to fail. It isolates generic unexpected-token diagnostics on a target where `{` is not otherwise legal.

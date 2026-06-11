# Research: sources/llvm-project/llvm/test/MC/AsmParser/sse2avx-att.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AsmParser/sse2avx-att.s`
Checks `-x86-sse2avx` rewriting of legacy SSE instructions into VEX forms in AT&T syntax, including tricky variable-operand instructions like `blendv*` and `insertps`. Integration role is assembler-side instruction canonicalization/upgrade.

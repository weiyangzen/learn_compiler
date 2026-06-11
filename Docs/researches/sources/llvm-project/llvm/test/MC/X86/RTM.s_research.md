# Research: sources/llvm-project/llvm/test/MC/X86/RTM.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RTM.s`
- Purpose: checks Intel RTM instruction encodings: `xabort`, `xbegin`, `xend`, `xtest`.
- Important coverage: `xabort` immediate byte, fixed no-operand opcodes, and `xbegin` with wildcard bytes `A` because its relative displacement is fixup-dependent.
- Integration role and risks: important example of using non-literal `FileCheck` bytes for relocatable branch-like encodings. It validates encoding shape, not the exact branch delta computation.

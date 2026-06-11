# Research: sources/llvm-project/llvm/test/MC/X86/RDSEED-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDSEED-64.s`
- Purpose: x86-64 `rdseed` test across word/dword/qword destination sizes.
- Important coverage: `%r13w`, `%r13d`, `%r13`; demonstrates prefix layering analogous to `RDRAND-64.s` but with `/7`.
- Integration role and study notes: complements the RDRAND tests by asserting the same opcode family with a different ModRM.reg extension.

# Research: sources/llvm-project/llvm/test/MC/X86/PPRO-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/PPRO-64.s`
- Purpose: x86-64 version of the PPRO instruction test.
- Important coverage: same opcode families, but integer `cmov*` uses `%r13d` to force REX prefixes; includes both `sysexitl` and `sysexitq`, showing `REX.W` changes only the latter.
- Integration role and risks: validates 64-bit encoding paths while reusing the same architectural instruction family. x87/system instructions are unchanged, so this file mainly matters for REX interactions.

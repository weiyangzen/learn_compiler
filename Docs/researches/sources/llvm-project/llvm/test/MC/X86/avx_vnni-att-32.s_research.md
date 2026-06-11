# Research: sources/llvm-project/llvm/test/MC/X86/avx_vnni-att-32.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_vnni-att-32.s`
- Purpose: 32-bit AT&T syntax version of the AVXVNNI VEX tests.
- Important configuration: `-mattr=+avxvnni`; covers XMM/YMM, register and memory forms, and all four dot-product mnemonics, with explicit `{vex}` where needed.
- Dependencies/integration: AVXVNNI instruction definitions, VEX encoding, and 32-bit address parsing.
- Integration role: completes the AVXVNNI syntax/target matrix by pairing with the Intel 32-bit and 64-bit tests.
- Risks/study notes: the file mirrors the Intel 32-bit coverage closely, so divergence between the two would strongly indicate a parser-side regression rather than backend encoding drift.

# Research: sources/llvm-project/llvm/test/MC/Mips/mips-control-instructions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-control-instructions.s`
- Purpose: baseline MIPS32/MIPS64 control and trap instruction encoding test.
- Important symbols/config: dual `CHECK32`/`CHECK64`; covers `break`, `eret`, `deret`, `di`, `ei`, `wait`, and trap/trap-immediate families `teq/tge/tgeu/tlt/tltu/tne` plus `teqi/.../tnei`, with `-show-inst`.
- Integration/risk/study notes: standard MIPS counterpart to microMIPS trap/control coverage; checks that 32-bit and 64-bit targets share these encodings where expected.

# Research: sources/llvm-project/llvm/test/MC/Mips/nabi-regs.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/nabi-regs.s`
- Purpose/coverage: verifies ABI-dependent symbolic register naming for `a4`-`a7` and shifted `t*` names under O32/O64 vs N32/N64.
- Notes: It uses the same instructions across multiple ABI selections and checks printed register numbers, so this is a register-name table regression rather than opcode coverage. Good study note: the file explains the NABI rationale directly in comments.

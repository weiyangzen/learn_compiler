# Research: sources/llvm-project/llvm/test/MC/X86/apx/tzcnt-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/tzcnt-att.s`
- Purpose: AT&T-syntax APX test for `tzcnt` with `{evex}` and `{nf}`.
- Important symbols/config: covers w/l/q register-register and memory-register forms with one complex addressing mode; no negative architecture run.
- Dependencies/integration: checks EVEX encoding of a BMI-style instruction under APX register-extension rules.
- Risks: coverage is narrow: no 3-operand APX form, no relocation, no i386 rejection; mainly guards basic EVEX/NF encoding stability.
- Study notes: the `{nf}` variant only changes the EVEX prefix nibble, not opcode `0xf4` or operand structure.

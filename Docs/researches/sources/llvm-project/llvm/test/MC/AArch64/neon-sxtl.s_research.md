# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-sxtl.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-sxtl.s`
Purpose: alias test for signed lengthening `sxtl/sxtl2`, which must encode as `sshll/sshll2` with `#0`. Important symbols are explicit CHECK lines against canonical `sshll` spellings rather than `sxtl`, showing alias normalization. Integration role is parser alias coverage for common widening syntax sugar; risk is that only signed aliases are present in this file. Study note: this is a clean example of LLVM choosing canonical opcode mnemonics over preserving the source alias.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frinta.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frinta.s`
This positive test covers SME2 `frinta` over two-list vector operands, checking both 2-register and 4-register group forms. The RUN lines validate encode/decode, missing-feature rejection, and disassembly canonicalization for `.s` lists only. The file’s integration role is narrow but useful: it isolates the opcode identity for `frinta` from the otherwise shared vector-list machinery used by the neighboring `frint*` instructions.

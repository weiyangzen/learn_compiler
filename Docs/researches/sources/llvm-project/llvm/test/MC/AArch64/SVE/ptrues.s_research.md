# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrues.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ptrues.s`
Positive MC test for `ptrues`; it exercises the same pattern/immediate space as `ptrue.s`, but the encodings differ in the opcode bits (`0x19/0x59/0x99/0xd9` lanes) and `all` again aliases to the no-pattern spelling. It anchors assembler, objdump, and feature-gate behavior for the `ptrues` instruction; risk is mostly exact pretty-print and byte-pattern sensitivity.

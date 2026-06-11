# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilels.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilels.s`
Positive MC test for `whilels`, with the same RUN harness as the other `while*` files. It validates instruction text, byte encodings, required features (`sme2` or `sve2p1`), and object-disassembly stability across predicate-register and pair-list syntaxes; practical study note: compare bit patterns against `whilelo.s`/`whilelt.s` to see relation-specific opcode fields.

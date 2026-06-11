# Research: sources/llvm-project/llvm/test/MC/X86/apx/rol-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/rol-att.s`
Very broad AT&T test for `rol` across immediate, `cl`, and implicit-one counts; `{evex}` and `{nf}`; reg and memory operands; and APX explicit-destination forms, with i386 rejection. It is a central regression for shift/rotate opcode-group `/0` plus APX operand-surface changes, but carries high maintenance weight from the massive exact-byte matrix.

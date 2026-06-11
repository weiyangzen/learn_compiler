# Research: sources/llvm-project/llvm/test/MC/X86/apx/rcl-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/rcl-att.s`
Large AT&T matrix for `rcl` covering immediate counts, `cl` counts, implicit-one forms, reg/mem operands, unary EVEX forms, and APX explicit-destination forms, with i386 rejection. It is a high-value regression because it spans opcode families `c0/c1/d0/d1/d2/d3` and APX operand-surface expansion; risk is heavy brittleness from exact bytes and `ERROR-COUNT-47`.

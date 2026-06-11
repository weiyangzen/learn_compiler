# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips1.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips1.s`
Focused rejection suite for instructions removed or gated off in `mips32r6`, run with `not llvm-mc` and checked only on stderr. It covers old alias/immediate forms (`add`, `addi`, `sub`), deprecated FP compare variants (`c.ngl.d`, `c.ngle.d`, `c.sf.*`), HI/LO register moves, and `mult/multu`; comments explicitly exclude `div/divu` because r6 re-encodes them elsewhere. Integration-wise this ensures feature checks happen before alias acceptance; the main study note is the subtle interaction between pseudo lowering and ISA gating.

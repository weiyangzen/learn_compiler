# Research: sources/llvm-project/llvm/test/MC/ARM/neon-pairwise-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-pairwise-encoding.s`
Purpose: validates pairwise arithmetic/reduction-style NEON instructions: `vpadd`, `vpaddl`, `vpadal`, `vpmin`, and `vpmax`. Important symbols/config: tests both explicit 3-operand forms and implied-destination 2-operand aliases such as `vpadd.i8 d17, d16` canonicalizing to `d17, d17, d16`; covers signed/unsigned/f32, and `d`/`q` classes. Dependencies/integration: depends on alias parsing plus correct selection among related pairwise opcodes and widening/accumulating variants. Risks/study notes: useful to compare reduction-like widening ops (`vpaddl`, `vpadal`) against pairwise min/max opcode families; no negative tests for unsupported widths like `f64`.

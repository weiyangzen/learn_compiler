# Research: sources/llvm-project/llvm/test/MC/VE/VLD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VLD.s`
Vector load family: `vld`, `vldu`, `vldl.sx/zx`, `vld2d`, `vldu2d`, `vldl2d.sx/zx`, each with optional `.nc`, scalar base vs immediate address, and different destination vectors. Dependencies are vector memory opcode tables and mixed scalar-address parsing. Role is foundational VE vector-memory coverage. Risk is moderate due to the number of sibling opcodes sharing syntax.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1q.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1q.s`
Purpose: positive encoding coverage for `st1q`. Symbols/config: SVE2.1-only; uses predicate `p0..p7`, vector base `[zN.d, xM]` or `[zN.d]`, and single `{zN.q}` tuples. Deps/integration: encode/decode and unknown-disassembly regression for the vector-indexed store family. Risks/study: concise reference for the unusual vector-base addressing syntax.

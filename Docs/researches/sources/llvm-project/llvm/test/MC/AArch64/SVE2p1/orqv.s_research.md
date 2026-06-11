# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/orqv.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/orqv.s`
Purpose: positive encoding coverage for `orqv` across `.b/.h/.s/.d`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; destination is Neon `vN`, predicate restricted to `p0..p7`, source is `zN.<elt>`. Deps/integration: checks encoding tables, feature gating, and unknown disassembly when both feature bits are disabled. Risks/study: this file is a compact map of how element width flips the middle opcode byte.

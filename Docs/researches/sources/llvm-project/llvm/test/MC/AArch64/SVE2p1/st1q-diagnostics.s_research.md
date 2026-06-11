# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1q-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1q-diagnostics.s`
Purpose: negative coverage for vector-plus-scalar-address `st1q`. Symbols/config: rejects bad `p0..p7` predicate usage, wrong order of base/index operands, use of `sp` as scalar offset register, and wrong source element suffix in `[zN.d, xM]`. Deps/integration: exercises less common addressing parser paths unique to `q` stores. Risks/study: this file is important because its addressing form is structurally unlike the `xbase, xoffset` structured stores.

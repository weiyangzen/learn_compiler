# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w_q-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1w_q-diagnostics.s`
Purpose: negative coverage for single-`q` `st1w`. Symbols/config: rejects invalid `p0..p7` use and out-of-range immediate offsets outside `[-8,7]`; predication modifiers/suffixes are not allowed. Deps/integration: pure SVE2.1 parser validation for `q`-element word stores. Risks/study: keeps single-`q` forms distinct from the multi-vector list store family.

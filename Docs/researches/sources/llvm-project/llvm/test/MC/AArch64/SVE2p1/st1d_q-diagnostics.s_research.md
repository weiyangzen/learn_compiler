# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d_q-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st1d_q-diagnostics.s`
Purpose: negative coverage for SVE2.1-only scalar-list `st1d {zN.q}` form. Symbols/config: rejects non-restricted predicates, predication modifiers/suffixes, and immediate range outside `[-8,7]`; the visible leading `-26` line is anomalous file content and likely intentional corruption/noise. Deps/integration: tests pure `+sve2p1` parser behavior rather than SME2 sharing. Risks/study: the stray first line is a maintenance hazard if tools ever start parsing it differently.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st2q-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st2q-diagnostics.s`
Purpose: negative coverage for `st2q` structured `q` stores. Symbols/config: rejects bad `p0..p7` usage, invalid `/m` modifier, wrong suffix on predicates, and immediates not multiples of 2 or outside `[-16,14]`. Deps/integration: matcher regression for tuple-size-specific immediate rules. Risks/study: immediate constraints scale with tuple count; this file makes that explicit.

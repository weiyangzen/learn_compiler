# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/udot-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/udot-diagnostics.s`
Purpose: negative validation for unsigned halfword `udot` lane and full-vector forms. Symbols/config: checks lane range `[0,3]`, invalid destination/source width combinations, and repeats failures after `movprfx`. Deps/integration: matcher regression for indexed and non-indexed dot-product forms. Risks/study: paired with `sdot-diagnostics.s`; keeping both in sync matters.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/dot-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/dot-diagnostics.s`
- Purpose: negative diagnostics for new SVE2p3 `sdot`/`udot` forms, including indexed-lane variants.
- Important symbols/configuration: rejects unsupported widths, bad source/dest width combinations, out-of-range lane indices, and invalid indexed register ranges such as `z8.b[0]`.
- Dependencies/integration: pure assembler validation with exact message checking.
- Risks/study notes: especially valuable for learning lane constraints: `.b[index]` lane must be in `[0,7]`, and indexed forms impose tighter register selection rules than unindexed ones.

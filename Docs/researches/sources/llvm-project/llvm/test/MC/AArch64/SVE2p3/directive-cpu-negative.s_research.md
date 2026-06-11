# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-cpu-negative.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-cpu-negative.s`
- Purpose: verifies `.cpu` feature toggles correctly remove `sve2p3` support.
- Important symbols/configuration: `.cpu generic+sve2p3` then `.cpu generic+nosve2p3`.
- Dependencies/integration: tests CPU-string parsing and how it feeds feature bits used by instruction validation.
- Risks/study notes: complements `.arch` and `.arch_extension` tests; together these three files cover all major user-facing feature-selection directives.

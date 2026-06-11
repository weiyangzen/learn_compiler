# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-arch_extension-negative.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/directive-arch_extension-negative.s`
- Purpose: same feature-disable scenario as above, but via `.arch_extension`.
- Important symbols/configuration: `.arch_extension sve2p3` then `.arch_extension nosve2p3`; failure is checked on `addqp`.
- Dependencies/integration: covers extension toggling path separate from full `.arch` parsing.
- Risks/study notes: useful to distinguish base-arch selection from incremental extension enable/disable behavior.

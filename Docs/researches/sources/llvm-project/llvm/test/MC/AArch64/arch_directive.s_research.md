# Research: sources/llvm-project/llvm/test/MC/AArch64/arch_directive.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arch_directive.s`
- Purpose: textual assembly output test for `.arch` and `.arch_extension` directives.
- Important symbols/configuration: enabling `+lse` via `.arch` and separately via `.arch_extension` must allow `cas`; emitted assembly should preserve directive ordering.
- Dependencies/integration: tests parser plus assembly printer rather than binary encoding.
- Risks/study notes: confirms directives are round-tripped into printed assembly, which matters for tools that re-emit parsed source.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/bfmmla-diagnostics.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/bfmmla-diagnostics.s`
- Purpose: negative diagnostics for `bfmmla`, specifically rejecting unsupported element widths.
- Important symbols/configuration: assembled with `-mattr=+sve-b16mm`; only `z*.h` is intended to be valid, while `.b`, `.s`, and `.d` forms must raise `invalid element width`.
- Dependencies/integration: uses `FileCheck` line-relative matching to pin exact error locations and ensure no duplicate diagnostics.
- Risks/study notes: focused narrowly on operand typing, not encoding; good reference for assembler semantic checks distinct from feature gating.

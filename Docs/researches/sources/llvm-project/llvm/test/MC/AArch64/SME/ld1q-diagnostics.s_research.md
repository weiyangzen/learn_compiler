# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ld1q-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ld1q-diagnostics.s`
- Purpose: negative tests for quadword tile loads.
- Important symbols/config: tiles are `za[0-15]{h,v}.q`, selector immediate must be exactly `0`, and indexed memory must use `lsl #4`.
- Dependencies/integration: parser/diagnostic coverage via `llvm-mc`.
- Risks/study notes: the `.q` form is a special-case lane-selection model: row register remains constrained but sub-lane offset disappears.

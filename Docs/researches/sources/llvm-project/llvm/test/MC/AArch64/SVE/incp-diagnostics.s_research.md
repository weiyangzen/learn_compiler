# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/incp-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/incp-diagnostics.s`
Purpose: negative coverage for `incp`, which increments by active predicate count. Important checks reject invalid destination classes (`sp`, wrong vector width) and malformed predicate operands (`p0`, decorated scalar predicates, wrong element suffixes), plus predicated MOVPRFX incompatibility. Integration role: validates the distinctive predicate-operand syntax of `incp`. Risks/study notes: unlike `inc*` pattern forms, this instruction consumes an actual typed predicate register (`p?.b/.h/.s/.d`).

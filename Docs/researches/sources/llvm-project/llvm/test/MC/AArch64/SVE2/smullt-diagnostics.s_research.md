# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullt-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullt-diagnostics.s`
Diagnostic companion for `smullt`, validating the top-half widening form’s register restrictions, lane limits, illegal widths, and `movprfx` hazard handling. Integration is straight MC parser regression; risk is low semantic breadth but high sensitivity to emitted error text.

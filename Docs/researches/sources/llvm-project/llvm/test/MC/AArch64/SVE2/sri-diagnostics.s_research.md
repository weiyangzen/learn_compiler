# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sri-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sri-diagnostics.s`
Negative immediate test for `sri`, validating per-width immediate ranges (`1..8/16/32/64`), rejecting width mismatches, and flagging `movprfx` incompatibility. This is a clean immediate-field parser reference with no predicate or lane complexity.

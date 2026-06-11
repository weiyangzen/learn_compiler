# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnb-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshrnb-diagnostics.s`
Negative test for `sqrshrnb`, checking per-width immediate ranges (`1..8`, `1..16`, `1..32`), invalid narrowing width combinations, and `movprfx` incompatibility. It is a classic immediate-narrowing parser test, with no indexed lanes or predicates.

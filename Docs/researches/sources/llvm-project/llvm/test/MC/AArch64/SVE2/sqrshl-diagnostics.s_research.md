# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshl-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqrshl-diagnostics.s`
Negative predicated destructive test for `sqrshl`, checking destination/source identity, element-width matching, and valid restricted merging predicates. This follows the standard SVE2 predicated binary-op diagnostic template and mainly protects parser invariants.

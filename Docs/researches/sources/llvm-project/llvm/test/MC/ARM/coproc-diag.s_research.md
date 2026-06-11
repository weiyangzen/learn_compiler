# Research: sources/llvm-project/llvm/test/MC/ARM/coproc-diag.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/coproc-diag.s`
- Purpose: regression ensuring VFP/NEON coprocessor numbers do not spuriously trigger operand errors on older ARM targets.
- Important symbols/config: `armv5` and `armv6`; uses `ldc p10`, `ldc2 p11`, `ldcl p11`; only check is absence of `invalid operand` diagnostics.
- Dependencies/integration: touches coprocessor operand acceptance rules independent of later architectural feature gating.
- Risks/study notes: very small sanity check, but useful because p10/p11 are special-cased in newer profiles and easy to over-restrict globally.

# Research: sources/llvm-project/llvm/test/MC/Mips/macro-divu-bad.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-divu-bad.s`
- Purpose/config/deps/integration: Unsigned 32-bit divide diagnostic test, matching the structure of `macro-div-bad.s`. It checks R6 rejection and non-R6 zero-divisor warnings.
- Risks/study notes: Like the other `*-bad` files, it is brittle to warning-text changes and intentionally sparse. Its role is to pin front-end policy, not codegen richness.

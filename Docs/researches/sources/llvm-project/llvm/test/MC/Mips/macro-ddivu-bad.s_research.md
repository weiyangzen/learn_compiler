# Research: sources/llvm-project/llvm/test/MC/Mips/macro-ddivu-bad.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddivu-bad.s`
- Purpose/config/deps/integration: Negative/diagnostic counterpart for unsigned 64-bit divide macros. It verifies unsupported CPU errors on 32-bit and R6 targets, plus division-by-zero warnings on `mips64r2`.
- Risks/study notes: Coverage is intentionally narrow and almost entirely about diagnostics, not lowering. It serves as the unsigned mirror of the signed bad-path tests.

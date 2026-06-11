# Research: sources/llvm-project/llvm/test/MC/Mips/macro-ddiv-bad.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-ddiv-bad.s`
- Purpose/config/deps/integration: Feature-gating and warning test around 64-bit divide macros across `mips32r2`, `mips32r6`, `mips64r6`, and `mips64r2`. In the visible body the mnemonic under test is `ddivu`, and the file checks both unsupported-CPU errors and zero-divisor warnings.
- Risks/study notes: The visible filename and body do not match, which makes the test easy to misread during maintenance. Diagnostic wording is hard-coded, so any cleanup in warning text will need synchronized test edits.

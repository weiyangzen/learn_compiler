# Research: sources/llvm-project/llvm/test/MC/Mips/mips-register-names-invalid.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-register-names-invalid.s`
- Purpose/coverage: regression test for invalid register-number diagnostics, specifically `$32` which previously triggered an assertion instead of a normal error.
- Integration/risk/study notes: minimal parser-hardening test covering both standalone register operands and memory-base operands; useful study note is that it targets an off-by-one bug in numeric register validation.

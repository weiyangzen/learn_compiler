# Research: sources/llvm-project/llvm/test/MC/X86/apx/ccmp-att-error.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-att-error.s`
- Purpose: negative AT&T parser test for APX conditional-compare flag-annotation syntax.
- Important details: intentionally malformed `ccmpeq` lines check specific diagnostics for missing `{`, missing `dfv`, missing `=`, malformed separator handling, invalid flags (`pf`), duplicate flags, and missing closing `}`; line/column accuracy is part of the contract.
- Integration/risk/study notes: this guards the directive-like `{dfv=...}` parser, not instruction encoding; the largest risk is diagnostic drift when parser recovery or tokenization changes.

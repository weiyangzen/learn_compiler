# Research: sources/llvm-project/llvm/test/MC/AArch64/invalid-instructions-spellcheck.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/invalid-instructions-spellcheck.s`
Purpose: tests mnemonic spell-check suggestions. Important behavior is no suggestion for garbage far from known mnemonics, selective suggestions for `addd`, and filtering out NEON-only candidates when `-mattr=-neon`; integration is assembler diagnostic UX tied to active feature sets.

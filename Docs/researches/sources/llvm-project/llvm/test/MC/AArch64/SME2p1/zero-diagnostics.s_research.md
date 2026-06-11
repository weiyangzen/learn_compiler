# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/zero-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/zero-diagnostics.s`
- Purpose: negative MC test for SME2.1 `zero za.d` parsing/validation.
- Key coverage: rejects bad immediate forms (`8`, `-1`, malformed ranges), wrong select register (`w7`, `w12` instead of `w8`-`w11`), and wrong ZA suffix (`za.s` when `.d` is required).
- Integration role: drives assembler diagnostic text stability with `not llvm-mc ... | FileCheck`.
- Risks/study notes: error strings are very specific, so backend wording changes will break this test even if behavior is still correct.

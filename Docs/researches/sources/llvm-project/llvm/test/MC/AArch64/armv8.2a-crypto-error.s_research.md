# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto-error.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto-error.s`
- Purpose: negative tests for SHA3/SM3 immediate and lane validation.
- Important symbols/configuration: rejects `xar` immediates outside `[0,63]` and SM3 lane indices outside `[0,3]`.
- Dependencies: immediate-range checking and vector-lane diagnostics for crypto instructions with by-element operands.
- Integration role: ensures operand validators report precise ranges and caret positions rather than generic invalid-operand failures.
- Risks: depends on exact error ordering and message wording.
- Study notes: this file isolates operand-range validation, unlike the larger feature-gating crypto file.

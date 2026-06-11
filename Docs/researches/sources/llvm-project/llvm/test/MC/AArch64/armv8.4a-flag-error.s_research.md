# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flag-error.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flag-error.s`
- Purpose: negative-only validation for Armv8.4 flag-manipulation instruction `rmif`.
- Important symbols/configuration: rejects bad first immediate outside `[0,63]`, bad mask immediate outside `[0,15]`, and invalid use of `sp` as the source register.
- Dependencies: operand-range checks and GPR-class validation.
- Integration role: focused guard against parser/validator regressions for a newer instruction without coupling to encoding goldens.
- Risks: no positive coverage here, so failures only tell you validation changed, not whether encoding still works elsewhere.
- Study notes: `rmif` uses two distinct immediate domains, which is the main detail preserved by this file.

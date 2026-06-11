# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsw-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsw-diagnostics.s`
Purpose: negative validation for signed replicated word loads `ld1rsw`. Important checks enforce multiples-of-4 offsets in `[0,252]`, require destination `.d`, restricted predicates, and MOVPRFX incompatibility. Integration role: parser/semantic guard for sign-extending 32-bit scalar loads into 64-bit elements. Risks/study notes: this is the simplest signed-replicated family member because only `.d` is valid.

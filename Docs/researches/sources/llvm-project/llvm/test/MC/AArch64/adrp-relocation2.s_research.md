# Research: sources/llvm-project/llvm/test/MC/AArch64/adrp-relocation2.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-relocation2.s`
- Purpose: targeted test for the `:pg_hi21_nc:` relocation modifier.
- Important symbols/configuration: single instruction `adrp x0, :pg_hi21_nc:sym` expecting `R_AARCH64_ADR_PREL_PG_HI21_NC`.
- Dependencies/integration: object relocation emission via `llvm-readobj`.
- Risks/study notes: very focused ABI test; useful as the minimal reference for this specific modifier spelling.

# Research: sources/llvm-project/llvm/test/MC/AArch64/adrp-auth-relocation.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-auth-relocation.s`
- Purpose: tests authenticated GOT-page relocation syntax on `adrp`.
- Important symbols/configuration: `adrp x0, :got_auth:sym` should emit `R_AARCH64_AUTH_ADR_GOT_PAGE`; ILP32 must reject it.
- Dependencies/integration: ELF relocation generation via `llvm-readobj -r`, plus triple-specific validation for `_ilp32`.
- Risks/study notes: clearly separates syntax acceptance from ABI support; ILP32 limitation is part of the expected behavior.

# Research: sources/llvm-project/llvm/test/MC/AArch64/adrp-relocation.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/adrp-relocation.s`
- Purpose: relocation coverage for several `adrp` relocation kinds in LP64 and ILP32.
- Important symbols/configuration: tests plain page relocations, GOT page, GOTTPREL page, and TLSDESC page forms.
- Dependencies/integration: object emission plus relocation dumping; checks both standard and `R_AARCH64_P32_*` relocation names.
- Risks/study notes: the comment explains an important design point: the assembler does not resolve these locally because final page relationships depend on link-time placement.

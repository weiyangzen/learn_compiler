# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-large-relocs.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-large-relocs.s`
- Purpose: validates MOVW-class large relocation modifiers (`abs_g0..g3`, `prel_g0..g3`, `_nc` variants) in both assembly printing and ELF relocation emission.
- Important symbols/configuration: `movz/movk` samples across 16-bit chunks and signed/PC-relative families; object checks expect `R_AARCH64_MOVW_*` relocations.
- Dependencies/integration role: exercises modifier parsing, generic `fixup_aarch64_movw` creation, and ELF relocation selection by relocation suffix and register width.
- Risks: only chunked MOV relocations are covered; no negative tests for illegal modifier/register combinations.
- Study notes: compact reference for the correspondence between `#:abs_gN:` / `#:prel_gN:` syntax and emitted relocation names.

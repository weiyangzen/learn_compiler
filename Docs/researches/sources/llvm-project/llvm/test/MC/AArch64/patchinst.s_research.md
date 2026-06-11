# Research: sources/llvm-project/llvm/test/MC/AArch64/patchinst.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/patchinst.s`
Purpose: validates relocation ordering around `.reloc` with `R_AARCH64_PATCHINST`.
Important symbols/configuration: emits two branches plus two manual `.reloc` directives; checks that `R_AARCH64_PATCHINST` follows `R_AARCH64_JUMP26`.
Dependencies/integration: targets ELF relocation emission/order in MC object writer, not instruction encoding.
Risks/study notes: ordering-sensitive; useful because relocation consumers may depend on stable sequencing.

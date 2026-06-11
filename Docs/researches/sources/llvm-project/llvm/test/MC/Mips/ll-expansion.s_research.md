# Research: sources/llvm-project/llvm/test/MC/Mips/ll-expansion.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ll-expansion.s`
Comprehensive expansion test for `ll` across MIPS32/N32/N64 and pre-R6 vs R6, in static and PIC addressing forms. Key behaviors are direct encoding for encodable offsets, synthesized address materialization for large displacements, 64-bit symbol materialization via `HIGHEST/HIGHER/HI16/LO16`, R6-specific `aui`/`addiu`/`daddiu` sequences, and GOT/GOT_DISP paths under `.option pic2`. Integration role is address-lowering policy for load-linked, not just encoding; major study note is that R6 prefers explicit base computation plus `ll 0(base)` where earlier ISAs use wider offset forms directly.

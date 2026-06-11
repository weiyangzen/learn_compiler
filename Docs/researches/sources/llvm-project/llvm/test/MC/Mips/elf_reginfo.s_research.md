# Research: sources/llvm-project/llvm/test/MC/Mips/elf_reginfo.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_reginfo.s`
Section-presence test for ABI-specific register info containers. N64 should emit `.MIPS.options` with `SHT_MIPS_OPTIONS`, while N32 should emit `.reginfo` with `SHT_MIPS_REGINFO`; checks also assert alignments and entry sizes. Integration role is ELF section-layout policy for legacy MIPS ABI metadata.

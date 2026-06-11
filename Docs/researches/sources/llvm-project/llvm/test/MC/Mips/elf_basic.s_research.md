# Research: sources/llvm-project/llvm/test/MC/Mips/elf_basic.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/elf_basic.s`
Minimal ELF header sanity test across big/little-endian and 32/64-bit MIPS triples. It checks only ELF class/data encoding and one `OS/ABI` field in the LE64 case, so its purpose is smoke-testing target selection rather than full header policy. Low dependency surface; low risk, but narrow coverage.

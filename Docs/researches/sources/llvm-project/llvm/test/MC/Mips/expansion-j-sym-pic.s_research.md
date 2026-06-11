# Research: sources/llvm-project/llvm/test/MC/Mips/expansion-j-sym-pic.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/expansion-j-sym-pic.s`
Macro-expansion test for `j symbol` under PIC mode, across O32/N32/N64 and microMIPS, plus ELF object verification. Core behavior is that PIC `j` to symbols expands to a branch (`b`) with PC-relative fixups/relocations rather than absolute `j`, with special cases for local, weak, global, section, temporary, forward-local, and numeric targets. Integration role is ensuring textual expansion and direct object emission agree; risk is heavy dependence on exact temp-label naming and relocation formatting.

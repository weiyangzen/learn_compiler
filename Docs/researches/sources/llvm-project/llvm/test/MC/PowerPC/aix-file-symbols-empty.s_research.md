# Research: sources/llvm-project/llvm/test/MC/PowerPC/aix-file-symbols-empty.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/aix-file-symbols-empty.s`
AIX/XCOFF symbol-table test ensuring that when no `.file` directive is present, the emitted C_FILE debug symbol uses the literal name `.file`. It also checks surrounding function-like global symbols `.var1` and `.var2`; this is object-metadata behavior specific to XCOFF.

# Research: sources/llvm-project/llvm/test/MC/PowerPC/aix-file-symbols.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/aix-file-symbols.s`
Checks that multiple `.file` directives on AIX/XCOFF emit multiple C_FILE/XFT_FN symbols (`1.c`, `2.c`, `3.c`). The role is to validate source-file symbol emission, not instruction encoding.

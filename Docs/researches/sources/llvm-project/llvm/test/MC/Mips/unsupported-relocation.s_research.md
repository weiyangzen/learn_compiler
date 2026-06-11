# Research: sources/llvm-project/llvm/test/MC/Mips/unsupported-relocation.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/unsupported-relocation.s`
Negative test that `.byte x` and `.byte x+1` fail cleanly with “MIPS does not support one byte relocations” instead of crashing. It targets unsupported relocation width detection in object emission.

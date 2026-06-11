# Research: sources/llvm-project/llvm/test/MC/ELF/ifunc-reloc.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/ifunc-reloc.s`
Verifies relocations against global and local IFUNC symbols stay symbol-based rather than being collapsed to section symbols, enabling later dynamic-linker `IRELATIVE` style behavior. This is a subtle relocation-target selection test.

# Research: sources/llvm-project/llvm/test/MC/ELF/basic-elf-32.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/basic-elf-32.s`
A smoke test for 32-bit ELF object emission: function symbol typing, mergeable string sections, relocations in `.rel.text`, and symbol table contents for `main`/`puts`. It integrates x86 code emission, ELF relocation choice (`R_386_32`, `R_386_PC32`), and basic section/symbol metadata; useful as a compact end-to-end object layout example.

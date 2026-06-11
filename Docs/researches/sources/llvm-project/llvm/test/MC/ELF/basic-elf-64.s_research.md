# Research: sources/llvm-project/llvm/test/MC/ELF/basic-elf-64.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/basic-elf-64.s`
64-bit counterpart to the previous file, expanded to stress many branch mnemonics and relocation kinds including `R_X86_64_GOTPCREL` and repeated `R_X86_64_PLT32`. It is a broad integration test for x86-64 relocation selection, symbol typing, and `.rela.text` encoding; the large relocation block makes it a strong regression net for mnemonic aliases and addend conventions.

# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-osabi.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-osabi.yaml`
- Purpose: exhaustive table-driven coverage of `FileHeader.OSABI` parsing across standard names, aliases like `ELFOSABI_LINUX`, arch-specific numerics, and raw numeric input.
- Study note: the file is mainly an enum-to-byte mapping oracle; it matters because OSABI-dependent behaviors exist elsewhere, such as retain-flag decoding.

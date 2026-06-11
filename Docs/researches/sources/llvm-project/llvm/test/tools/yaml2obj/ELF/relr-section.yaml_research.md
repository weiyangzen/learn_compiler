# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relr-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relr-section.yaml`
- Purpose: comprehensive `SHT_RELR` coverage for 32/64-bit endianness-dependent entry serialization, custom `EntSize`, raw `Content`/`Size`, and structured `Entries`.
- Rules: 32-bit objects reject 64-bit-sized entry values, `Entries` cannot mix with `Content`/`Size`, default `EntrySize` is class-based, and empty RELR sections are valid.

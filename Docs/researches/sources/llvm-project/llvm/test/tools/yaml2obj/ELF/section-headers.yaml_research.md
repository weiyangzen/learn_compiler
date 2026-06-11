# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-headers.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-headers.yaml`
- Purpose: broad coverage for explicit `SectionHeaderTable` ordering, placement via `Offset`, middle-of-file insertion, and `NoHeaders` mode.
- Important details: reordering changes section indices seen by symbols/links, fills cannot appear in the header description, every real section must be either listed or excluded, multiple `SectionHeaderTable` chunks are rejected, and `NoHeaders: true` suppresses both header bytes and implicit `.shstrtab` emission.

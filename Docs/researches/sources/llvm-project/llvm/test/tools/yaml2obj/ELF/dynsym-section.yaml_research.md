# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynsym-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynsym-section.yaml`
- Purpose: focuses on explicitly listed `.dynsym` sections, especially when `.dynstr` is missing or when `Link`/`Offset` is manually overridden.
- Integration role: documents default `sh_link=0` without `.dynstr`, default linking to `.dynstr` when present, and explicit link-by-index or link-by-name override behavior.

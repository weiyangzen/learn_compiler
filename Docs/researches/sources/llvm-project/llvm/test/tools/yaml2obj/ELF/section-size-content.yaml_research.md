# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-size-content.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-size-content.yaml`
- Purpose: baseline `Content`/`Size` semantics for ordinary `SHT_PROGBITS` sections.
- Rules: content larger than size is an error, equal size is accepted, larger size zero-pads, size-only emits zeroes, no keys emits an empty section, and the final document also checks YAML error-location reporting.

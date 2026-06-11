# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec.yaml`
- Purpose: generic raw relocation-section payload handling through `Content`, `Size`, or structured `Relocations`.
- Rules: `Relocations` cannot mix with `Content`/`Size`, size/content padding rules match ordinary sections, and omitting all three yields an empty relocation section.

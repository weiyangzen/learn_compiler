# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/linker-options.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/linker-options.yaml`
- Purpose: tests `SHT_LLVM_LINKER_OPTIONS` emission from structured `Options` pairs or raw `Content`/`Size`.
- Important rules: each option requires both `Name` and `Value`, `Options` cannot mix with `Content`/`Size`, omitted payload keys produce an empty section, and string-dump output proves NUL-separated encoding.

# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/class-endianness.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/class-endianness.yaml`
- Purpose: validates `FileHeader.Class`/`Data` enum substitution via `[[BITS]]` and `[[ENCODE]]`, proving yaml2obj emits the expected ELF header identity bytes.
- Risks/integration: this is pure header-enum coverage for yaml enum parsing; bad enum values (`BITS=16`, empty `ENCODE`) must fail with `unknown enumerated scalar`.

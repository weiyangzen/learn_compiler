# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/invalid-alignment.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/invalid-alignment.yaml`
Purpose: negative COFF writer test for section alignment overflow. Important field: `Alignment: 16384` on `.text` triggers `section alignment is too large`. Integration role: enforces writer-side validation of encoded alignment bits. Study note: this is about YAML-to-binary validation, not parser behavior.

# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shname.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shname.yaml`
- Purpose: shows `ShName` can override the section-header string-table index without changing the actual `.shstrtab` contents.
- Integration role: important for binary-tooling tests that need mismatched displayed names vs stored string-table layout.

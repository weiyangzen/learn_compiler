# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/mixed-data.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/mixed-data.yaml`
Purpose: negative COFF writer test forbidding simultaneous `StructuredData` and `SectionData`. Integration role: validates that binary content sources are mutually exclusive. Study note: pairs with `invalid-raw-data.yaml`; together they define the section-content API boundaries.

# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/invalid-raw-data.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/invalid-raw-data.yaml`
Purpose: negative COFF test for incompatible section content specifications. Important rule: `StructuredData` and `SizeOfRawData` cannot coexist. Integration role: protects ambiguous raw-layout semantics in section emission. Study note: error location is YAML-source-specific, so parser diagnostics matter here.

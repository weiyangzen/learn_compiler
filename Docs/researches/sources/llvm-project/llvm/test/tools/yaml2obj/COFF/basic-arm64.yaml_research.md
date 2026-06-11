# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/basic-arm64.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/basic-arm64.yaml`
Purpose: basic PE/COFF ARM64 executable generation and round-trip. Important config: populated optional header with ARM64 image base, three sections including `.pdata`, and `ExceptionTable` directory pointing at `.pdata`. Integration role: sanity coverage for ARM64-specific COFF emission and `obj2yaml` re-dump of virtual addresses. Study note: minimal code bytes, but enough to validate header sizing and directory layout.

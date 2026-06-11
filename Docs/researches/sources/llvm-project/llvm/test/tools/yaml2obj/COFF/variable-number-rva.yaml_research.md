# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/variable-number-rva.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/variable-number-rva.yaml`
Purpose: tests `NumberOfRvaAndSize` defaults and non-default values in PE optional headers. Important coverage: omitted/default `16`, zero directories, truncated `6`, and extended `18` with extra `UnknownRVA/UnknownSize` slots; round-trip expectations adjust accordingly. Integration role: guards optional-header directory table sizing logic. Risk/study note: serializer behavior intentionally changes output verbosity when the count differs from 16.

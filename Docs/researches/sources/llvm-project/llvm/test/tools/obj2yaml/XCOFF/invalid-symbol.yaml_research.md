# Research: sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/invalid-symbol.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/invalid-symbol.yaml`
Purpose: negative XCOFF symbol tests. Important failure modes: invalid `SectionIndex` when resolving symbol section names, and invalid string-table offset when resolving symbol names. Integration role: covers two common symbol-layer corruption paths after basic header parsing succeeds. Risk/study note: the string-table test explicitly overrides `Length: 0`, so it documents how YAML can force malformed binary state.

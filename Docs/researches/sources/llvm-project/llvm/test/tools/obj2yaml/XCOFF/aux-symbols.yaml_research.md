# Research: sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/aux-symbols.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/aux-symbols.yaml`
Purpose: detailed XCOFF auxiliary symbol parsing coverage for 32-bit and 64-bit objects, plus error reporting on bad aux counts/types. Important symbols: `AUX_FILE`, `AUX_CSECT`, `AUX_FCN`, `AUX_EXCEPT`, `AUX_SECT`, `AUX_STAT`, `AUX_SYM`; encoding uses packed `SymbolAlignmentAndType` that round-trips into decoded fields. Integration role: exercises storage-class-specific aux interpretation in `obj2yaml`. Risk/study note: the negative cases are as important as the positive ones because XCOFF aux records are context-sensitive.

# Research: sources/sysprof/src/libsysprof/sysprof-document.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document.h`
- Purpose: public API for querying a loaded capture document.
- Key symbols: constructors are internal elsewhere, but this header exports lookup/list APIs for files, processes, traceables, samples, marks, counters, symbolization, callgraph generation, symbol serialization, save, and busy state.
- Dependencies/integration: depends on public `SysprofDocumentFile`, `SysprofDocumentProcess`, `SysprofDocumentTraceable`, `SysprofCallgraph`, `SysprofSymbol`, `SysprofTimeSpan`, and `GListModel`.
- Risks/study notes: API shape emphasizes lazy list-model views and async operations; consumers should expect returned models/objects to be newly referenced and potentially expensive to materialize.

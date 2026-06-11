# Research: sources/llvm-project/llvm/lib/XRay/FDRTraceWriter.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/FDRTraceWriter.cpp`
- Purpose: serializes XRay header and FDR records back into binary FDR format.
- Key symbols/config: `IndexedWriter`, `writeMetadata<Kind>()`, constructor header emission, and `visit(...)` methods for each record type.
- Dependencies/integration: depends on endian-aware LLVM writer utilities and the same record model used by the reader.
- Risks/study notes: metadata payloads are hard-capped/padded to 16 bytes, and function-record bit packing must stay consistent with `RecordInitializer` and runtime format definitions.

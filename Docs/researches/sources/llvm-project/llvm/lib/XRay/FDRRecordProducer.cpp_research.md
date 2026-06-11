# Research: sources/llvm-project/llvm/lib/XRay/FDRRecordProducer.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/FDRRecordProducer.cpp`
- Purpose: parses raw FDR bytes into typed `Record` objects.
- Key symbols/config: `MetadataRecordKinds`, `metadataRecordType()`, `isMetadataIntroducer()`, `findNextBufferExtent()`, and `FileBasedRecordProducer::produce()`.
- Dependencies/integration: depends on `XRayFileHeader`, `DataExtractor`, `RecordInitializer`, and record classes; first stage of FDR log loading in `Trace.cpp`.
- Risks/study notes: version-dependent semantics are central here (`EndOfBuffer` rejected for v2+, `CustomEventRecordV5` for v5, buffer-extents scanning for v3+); offset/accounting bugs would desynchronize the whole parse.

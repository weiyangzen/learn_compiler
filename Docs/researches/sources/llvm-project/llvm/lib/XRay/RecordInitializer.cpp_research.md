# Research: sources/llvm-project/llvm/lib/XRay/RecordInitializer.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/RecordInitializer.cpp`
- Purpose: decodes each concrete FDR record payload from a byte stream into record fields.
- Key symbols/config: per-record `visit(...)` decoders, `MetadataRecord::kMetadataBodySize`, version-aware custom-event decoding, and function-record bit unpacking.
- Dependencies/integration: used by `FDRRecordProducer` after deciding which record subclass to instantiate.
- Risks/study notes: this is the byte-level ABI contract for FDR logs; offset adjustment/padding logic is subtle, and function records intentionally decrement `OffsetPtr` to re-read the introducer byte as part of a 32-bit word.

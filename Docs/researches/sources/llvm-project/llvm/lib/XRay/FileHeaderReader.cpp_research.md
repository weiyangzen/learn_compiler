# Research: sources/llvm-project/llvm/lib/XRay/FileHeaderReader.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/FileHeaderReader.cpp`
- Purpose: reads the fixed-size 32-byte `XRayFileHeader` from a `DataExtractor`.
- Key symbols/config: `readBinaryFormatHeader`, field order (`Version`, `Type`, bitfield, `CycleFrequency`, `FreeFormData`), and explicit offset-progress checks.
- Dependencies/integration: shared by both naive and FDR log loaders in `Trace.cpp`.
- Risks/study notes: endianness is assumed by caller; `FreeFormData` is copied with raw `memcpy`, so malformed short buffers would be dangerous if earlier size/offset checks were bypassed.

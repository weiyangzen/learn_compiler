# Research: sources/llvm-project/llvm/lib/XRay/RecordPrinter.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/RecordPrinter.cpp`
- Purpose: renders individual XRay/FDR records as human-readable text.
- Key symbols/config: `formatv`-based `visit(...)` methods and type-specific formatting for metadata, function records, arguments, and custom payloads.
- Dependencies/integration: used directly and by `BlockPrinter`.
- Risks/study notes: mainly diagnostic code; `TypedEventRecord` formatting string visibly lacks a closing `>` in this file, which is worth checking if output looks odd.

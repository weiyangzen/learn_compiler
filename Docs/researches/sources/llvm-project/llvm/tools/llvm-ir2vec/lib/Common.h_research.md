# Research: sources/llvm-project/llvm/tools/llvm-ir2vec/lib/Common.h

Source group: `group-007204-6ce0ed8049da`
Grouped report: `Docs/researches/groups/group-007204-6ce0ed8049da_research.md`

## `sources/llvm-project/llvm/tools/llvm-ir2vec/lib/Common.h`
Purpose: shared small types/constants for both IR2Vec and MIR2Vec code. Important symbols are `ToolName`, `EmbeddingLevel`, `Triplet`, `TripletResult`, and `EntityList`; dependencies are only STL containers/strings. Integration role: avoids LLVM-IR/Machine-IR cross-coupling for common output concepts; risk is `ToolName` as a header-level `static const char*`, which duplicates per translation unit but is intentionally harmless.

# Research: sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer.h`
Purpose: declarations for local symbol lookup/indexing, subprocess-based LLVM symbolization, and the local `Symbolizer` implementation.

Important symbols/configuration: `FoundBinary`, `BinaryType`, `BinaryPathError`, `BinaryPathAttempt`, `BinaryLookupResult`, abstract `BinaryFinder`, concrete `LocalBinaryIndexer`/`LocalBinaryFinder`, `LLVMSymbolizerProcess`, `LocalSymbolizer`, and `MaybeLocalSymbolizer`.

Dependencies/integration: this is the main internal API surface consumed by symbolization orchestration code.

Risks/study notes: `BinaryLookupResult::ok()` only indicates binary discovery, not frame symbolization success. The finder abstraction separates path resolution from actual symbolization, which is important when studying the higher-level database workflow.

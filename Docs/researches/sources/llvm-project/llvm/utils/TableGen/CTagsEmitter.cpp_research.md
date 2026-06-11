# Research: sources/llvm-project/llvm/utils/TableGen/CTagsEmitter.cpp

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/CTagsEmitter.cpp`
- Purpose: TableGen backend `gen-ctags` that emits a ctags-compatible index of TableGen classes and definitions.
- Important symbols: `Tag` stores identifier, buffer path, and line; `CTagsEmitter::run` collects/sorts/emits; `CTagsEmitter::locate` chooses the first source location from `Record::getLoc()`.
- Dependencies: Relies on global `SrcMgr` state from TableGen parsing, plus `MemoryBuffer`, `SourceMgr`, `RecordKeeper`, and `Record`. Sorting uses tuple order `(Id, BufferIdentifier, Line)`.
- Integration role: Produces editor/navigation tooling output rather than compiler/runtime metadata. It indexes both full definitions and forward declarations for classes.
- Risks: `locate` falls back to default `SMLoc()` if no locations exist; downstream `Tag` construction assumes `SrcMgr.FindBufferContainingLoc(Location)` is meaningful, so malformed or synthetic records could be brittle. Output is line-number based, not search-pattern based, so edits can stale cached tags quickly.
- Study notes: Output header is classic ctags format 1 with sorted flag set. Definitions and classes share the same flat namespace in the output; no extra kind field is emitted.

# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerRefTypesIntPtrConv.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerRefTypesIntPtrConv.cpp`
- Purpose: `FunctionPass` that traps illegal `ptrtoint` / `inttoptr` conversions involving WebAssembly reference types.
- Important symbols/config: pass `WebAssemblyLowerRefTypesIntPtrConv`; type predicate `WebAssembly::isWebAssemblyReferenceType`; replacement trap is `llvm.debugtrap`.
- Dependencies/integration: scans IR instructions with `inst_iterator`; on a match, replaces uses with `PoisonValue`, inserts a `debugtrap`, and erases the original conversion.
- Risks/study notes: comments say uses become `null` or `0`, but implementation actually uses `poison`, so downstream consumers must tolerate poison semantics. The pass is intentionally conservative and turns questionable IR into an explicit trap rather than attempting legalization.

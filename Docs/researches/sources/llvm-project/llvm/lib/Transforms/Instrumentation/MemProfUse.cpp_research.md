# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemProfUse.cpp

Source group: `group-006667-8ca81f05f9f3`
Grouped report: `Docs/researches/groups/group-006667-8ca81f05f9f3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemProfUse.cpp`

Purpose: consumes MemProf profile data and annotates IR with allocation metadata, callsite metadata, indirect-call value profile metadata, and optional static-data section prefixes.

Important symbols/configuration:
- Matching/diagnostic CLI flags:
  - `memprof-match-hot-cold-new`
  - `memprof-print-match-info`
  - `memprof-print-matched-alloc-stack`
  - `memprof-print-function-guids`
  - `memprof-salvage-stale-profile`
  - `memprof-attach-calleeguids`
  - `memprof-matching-cold-threshold`
  - `memprof-annotate-static-data-prefix`
- Matching stats cover missing/mismatched profiles, matched alloc contexts/callsites, and global-var annotation outcomes.
- Hash helpers:
  - `computeStackId(...)` uses truncated BLAKE3 over `(FunctionGUID, LineOffset, Column)`.
  - `getStringContentHash` uses LLVM MD5 for string literals.

Dependencies and mechanics:
- Reads profile through `IndexedInstrProfReader`; rejects missing/non-MemProf inputs with `DiagnosticInfoPGOProfile`.
- `extractCallsFromIR` reconstructs caller/callee edges from debug info, including special handling for allocators with hot/cold variants.
- `computeUndriftMap` and `undriftMemProfRecord` use longest common subsequence to realign stale profile source locations against current IR.
- `readMemprof`:
  - looks up per-function MemProf records by GUID from `F.getName()`
  - builds leaf-location maps for allocation sites and callsites
  - reconstructs inlined call stacks from debug loc chains
  - matches allocation contexts via prefix inclusion and emits `!memprof` / `!callsite`
  - matches callsites and optionally adds indirect-call VP metadata with candidate callee GUIDs
- `annotateGlobalVariables` optionally assigns section prefixes `"hot"` or `"unlikely"` using data-access profile payload, with exceptions for explicit sections, linker declarations, reserved names, and optionally string literals.

Integration role:
- Bridges offline profile data into optimizer-visible IR metadata.
- Enables later allocation optimization, inlining/context-sensitive decisions, ICP assistance for indirect calls, and static data placement hints.

Risks:
- Matching quality depends heavily on debug info fidelity, especially linkage names, line offsets, and optionally column numbers.
- Local-linkage handling relies on `F.getName()` rather than `getIRPGOFuncName()` to match profiler GUID behavior; any naming drift still hurts lookup.
- Stale-profile salvage is heuristic and based on call-anchor LCS; false alignments are possible.
- Allocation matching only applies to allocator families recognized by `isAllocationWithHotColdVariant`.
- Global string literal annotation can be unstable by name, hence the content-hash fallback; if initializer is not a constant string, annotation is skipped.

Study notes:
- This file has two distinct responsibilities: dynamic allocation/callsite metadata attachment and static-data section-prefix annotation.
- The core conceptual model is “match IR debug-location call stacks against profiled call stacks by stack-id prefix”.
- `handleAllocSite` and `handleCallSite` are the best entry points for understanding what metadata gets attached and under what conditions.

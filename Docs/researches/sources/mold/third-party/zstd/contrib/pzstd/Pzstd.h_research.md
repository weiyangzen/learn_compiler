# Research: sources/mold/third-party/zstd/contrib/pzstd/Pzstd.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/Pzstd.h`
- Purpose: public/internal interface for the pzstd engine and shared runtime state.
- Important symbols/deps: `SharedState` owns `Logger`, `ErrorHolder`, and either a `ResourcePool<ZSTD_CStream>` or `ResourcePool<ZSTD_DStream>` depending on mode; declarations for `pzstdMain()`, `asyncCompressChunks()`, `asyncDecompressFrames()`, and `writeFile()`.
- Risks/study notes: resource-pool factory lambdas capture `this`, so pool lifetime must stay within `SharedState`; destructor explicitly resets pools first for that reason. The code depends on deprecated static-linking-only zstd stream init APIs.

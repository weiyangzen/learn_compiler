# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace_rest.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace_rest.cpp`
- Purpose: Holds backend-independent trace helpers: core ray shading dispatch, async-ish TGA write helper, and region entry points.
- Key symbols: `trace(ray*)`, `thread_io`, `trace_shm`, `trace_region`.
- Dependencies/integration: `trace()` delegates to `intersect_objects` and `shader`; `trace_shm` packages a `thr_parms` and calls the selected `thread_trace()` backend.
- Risks/study notes: `trace()` depends on `primary->depth > 0` for background fallback; `thread_io` assumes ownership of both `parms` and `buffer`; `trace_region()` currently ignores `tga` except in commented-out code.

# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.simple.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.simple.cpp`
- Purpose: Single-source backend that can compile as serial, OpenMP, or oneTBB via `RUNTIME` macros.
- Key symbols: `RUNTIME_SERIAL`, `RUNTIME_OPENMP`, `RUNTIME_TBB`, `parallel_thread()`, and `thread_trace()`.
- Dependencies/integration: Pulls in OpenMP or `oneapi/tbb.h` conditionally; the loop body uses `drawing_area` and `video->next_frame()` exactly once per row.
- Risks/study notes: `unsigned int local_mbox[mboxsize];` uses `mboxsize` as a byte count, so the array is much larger than intended; this backend also omits anti-aliasing entirely, so it is not feature-equivalent to the others.

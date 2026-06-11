# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.omp.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.omp.cpp`
- Purpose: OpenMP row-parallel renderer backend with optional anti-aliasing.
- Key symbols: `render_one_pixel()`, `parallel_thread()`, `thread_trace()`.
- Dependencies/integration: Uses `camray`, `trace`, `max_objectid`, `drawing_area`, `video->next_frame()`, and OpenMP `parallel for schedule(runtime)`.
- Risks/study notes: Anti-alias jitter uses global `rand()` behind an `omp critical`, which serializes that hot path; rendering state is copied into file-static globals before the parallel region, so reentrancy is poor.

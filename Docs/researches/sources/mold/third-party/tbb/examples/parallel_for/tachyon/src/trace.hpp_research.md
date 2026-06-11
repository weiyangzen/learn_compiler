# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.hpp`
- Purpose: Declares the tracing API plus per-thread/per-patch parameter structs shared across backend implementations.
- Key symbols: `thr_parms`, `patch`, `thr_io_parms`, `trace(ray*)`, `thread_trace`, `thread_io`, `trace_shm`, `trace_region`, and two recursive trace helpers.
- Dependencies/integration: `scenedef`, `ray`, `color`, and output buffer ownership are centralized here; each `trace.*.cpp` provides one `thread_trace` implementation behind the same API.
- Risks/study notes: Header exposes a lot of backend plumbing and shared globals (`global_buffer`), so swapping implementations is compile-time rather than encapsulated runtime polymorphism.

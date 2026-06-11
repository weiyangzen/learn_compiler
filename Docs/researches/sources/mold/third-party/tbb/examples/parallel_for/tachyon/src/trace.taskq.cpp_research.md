# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.taskq.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.taskq.cpp`
- Purpose: OpenMP task-queue backend that recursively subdivides the image into patches.
- Key symbols: `grain_size`, `DIVFACTOR`, recursive `parallel_thread(patch*, int)`, and env var `TASKQ_GRAINSIZE`.
- Dependencies/integration: Uses Intel/OpenMP task pragmas, `drawing_area` patch rendering, and the same ray/pixel kernel as other backends.
- Risks/study notes: Uses nonstandard `#pragma intel omp taskq`; recursive task generation plus stack `alloca` in leaves can stress runtime/stack; patch bounds mix inclusive and exclusive conventions and deserve close reading.

# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.threads2d.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/trace.threads2d.cpp`
- Purpose: Pthread backend using a prebuilt queue of 2D patches instead of row chunks.
- Key symbols: `work_queue_entry_t`, recursive `generate_work`, `generate_worklist`, `schedule_thread_work`.
- Dependencies/integration: Same core renderer, but patch scheduling happens before worker launch and workers pop queued `patch` objects.
- Risks/study notes: The work queue is heap-allocated and never freed in this file; patch generation is recursive and global-state driven; bounds conventions again need scrutiny because some dimensions are inclusive in generation but exclusive in drawing loops.

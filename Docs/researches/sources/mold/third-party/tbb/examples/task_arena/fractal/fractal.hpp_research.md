# Research: sources/mold/third-party/tbb/examples/task_arena/fractal/fractal.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/task_arena/fractal/fractal.hpp`
- Purpose: Declares the fractal renderer and the two-fractal orchestration class.
- Key symbols: `fractal` state (offsets, size, center, magnification, step, iterations), `fractal_group` state (`num_frames`, contexts, arenas, groups, active fractal).
- Dependencies/integration: Uses GUI drawing-memory types and TBB arena/group/context abstractions.
- Risks/study notes: `fractal_group` exposes many high-level control methods that cancel active context execution; correctness depends on cancellation-safe rerender behavior in `fractal.cpp`.

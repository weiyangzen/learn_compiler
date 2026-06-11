# Research: sources/mold/third-party/tbb/examples/task_arena/fractal/fractal.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/task_arena/fractal/fractal.cpp`
- Purpose: Implements Mandelbrot-like pixel computation, rectangular rendering, and two-fractal concurrent scheduling via task arenas/groups.
- Key symbols: `fractal::calc_one_pixel`, `render_rect`, `render`, `run`; `fractal_group::calc_fractal`, `run`, `switch_active`, `mouse_click`, `draw_borders`.
- Dependencies/integration: Uses global `video *v`, `silent`, `schedule_auto`, `grain_size`, TBB `parallel_for`, `blocked_range2d`, `task_group_context`, `task_arena`, `task_group`.
- Risks/study notes: Rendering copies `*this` before `parallel_for`, so interactive updates cancel and restart rather than mutate in-flight work; global `v` ties compute code directly to GUI output; `set_priorities()` is declared in the header but not implemented here.

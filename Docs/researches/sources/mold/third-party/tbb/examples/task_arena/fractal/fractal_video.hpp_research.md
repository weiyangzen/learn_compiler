# Research: sources/mold/third-party/tbb/examples/task_arena/fractal/fractal_video.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/task_arena/fractal/fractal_video.hpp`
- Purpose: Defines the GUI event adapter connecting keyboard/mouse input to `fractal_group`.
- Key symbols: `fractal_video` subclass of `video`, `on_mouse`, `on_key`, `on_process`, `set_fractal_group`.
- Dependencies/integration: Uses global `v`, global `single`, and `fractal_group` control APIs such as zoom/move/quality changes.
- Risks/study notes: Inline handler definitions keep logic simple; all control inputs bump minimum pending frames to keep the UI refreshing after interaction.

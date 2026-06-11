# Research: sources/mold/third-party/tbb/examples/task_arena/fractal/main.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/task_arena/fractal/main.cpp`
- Purpose: Entry point for GUI or console fractal runs, including CLI parsing and video initialization.
- Key symbols/configuration: Globals `silent`, `single`, `schedule_auto`, `grain_size`; uses `thread_number_range`, `num_frames`, `max_iterations`, and `fractal_video`.
- Dependencies/integration: Chooses between windowed `video.main_loop()` and console-mode direct `fractal_group::run()`.
- Risks/study notes: `threads.first > 0` changes GUI threading behavior, while `threads.last` configures fractal compute concurrency; this dual interpretation is specific to this sample and easy to misread.

# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tachyon_video.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tachyon_video.cpp`
- Purpose: Implements Tachyon’s UI/event loop glue around scene rendering, frame timing, and pause/recycle behavior.
- Key symbols: `tachyon_video::on_process()` runs `rt_renderscene(global_scene)`, updates the window title with elapsed time, and may invalidate the full drawing area; `on_key()` handles `Esc`, space, and `p`; `rt_finalize()` waits for GUI/event progress after a render.
- Dependencies/integration: Uses `global_scene`, `global_window_title`, `global_usegraphics`, `video`, `drawing_area`, `gettimer()/timertime()`, and UI messaging. It is the bridge between the renderer core and the `common/gui/video.hpp` abstraction.
- Risks/study notes: Strong reliance on globals and mutable `video` state; `sprintf` into a fixed buffer is unchecked; `rt_finalize()` busy-waits/sleeps and is platform-conditional, so responsiveness and shutdown semantics depend on GUI mode.

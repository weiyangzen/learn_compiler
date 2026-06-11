# Research: sources/mold/third-party/tbb/examples/common/gui/video.hpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/video.hpp`
Core GUI abstraction header defining `drawing_memory`, `video`, and `drawing_area`, along with platform-specific includes and an optional `WinMain` adapter. Important symbols are `video::get_color`, `get_drawing_memory`, raw packed-pixel writes, and event hooks `on_mouse`, `on_key`, `on_process`. Study note: all backends share the same global-buffer model, so this header explains their common assumptions.

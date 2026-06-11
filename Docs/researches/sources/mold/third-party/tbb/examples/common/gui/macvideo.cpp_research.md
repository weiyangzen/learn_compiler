# Research: sources/mold/third-party/tbb/examples/common/gui/macvideo.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/macvideo.cpp`
macOS/iOS-oriented backend using a global buffer, a detached pthread for `on_process`, and external Cocoa entrypoints like `cocoa_main`, `on_mouse_func`, and `on_key_func`. It also updates a shared `window_title` string for FPS display. Risks are loose cross-thread coordination and manual heap ownership for `window_title`.

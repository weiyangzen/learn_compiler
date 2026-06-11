# Research: sources/mold/third-party/tbb/examples/common/gui/xvideo.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/xvideo.cpp`
X11 backend with optional MIT-SHM and shared-pixmap acceleration, plus fallback to generic `XImage`. Important symbols are `vidtype`, `xerr_handler`, global `pthread_mutex_t`, and runtime handling of `WM_DELETE_WINDOW`. Risk is the most complex backend here: multiple resource modes, runtime SHM failure cases, and cross-thread display access guarded by a mutex.

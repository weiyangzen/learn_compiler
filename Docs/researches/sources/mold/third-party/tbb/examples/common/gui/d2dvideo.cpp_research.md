# Research: sources/mold/third-party/tbb/examples/common/gui/d2dvideo.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/d2dvideo.cpp`
Direct2D-backed Windows renderer layered on `winvideo.hpp`. It creates a factory, HWND render target, and bitmap, copies `g_pImg` into the bitmap on paint, maps mouse input to image coordinates, and invalidates updated subrectangles. Risk is global COM object lifetime management and missing explicit resize reallocation.

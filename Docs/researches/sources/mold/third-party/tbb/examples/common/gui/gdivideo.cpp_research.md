# Research: sources/mold/third-party/tbb/examples/common/gui/gdivideo.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/gdivideo.cpp`
GDI+ Windows renderer. It wraps `g_pImg` in a `Gdiplus::Bitmap`, repaints only invalidated regions, forwards mouse and key events, and cleans up GDI+ on termination. Integration role is the simpler Windows graphics backend.

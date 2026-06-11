# Research: sources/mold/third-party/tbb/examples/common/gui/CMakeLists.txt

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/CMakeLists.txt`
Builds a UI helper library selected by `EXAMPLES_UI_MODE` across console, GDI, Direct2D, macOS Cocoa/OpenGL, or X11. Important branches configure Windows resources/DirectX SDK, X11/Xext, or macOS bundle assets and set target properties accordingly. Risk is external GUI dependency drift and a lot of platform-specific packaging logic in one file.

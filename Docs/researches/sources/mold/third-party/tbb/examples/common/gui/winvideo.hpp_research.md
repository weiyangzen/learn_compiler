# Research: sources/mold/third-party/tbb/examples/common/gui/winvideo.hpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/winvideo.hpp`
Large inline Win32 runtime for the GUI examples. It handles class registration, window creation, console redirection, event/message pumping, threaded processing via `CreateThread`, FPS/update accounting, and wakeup synchronization. Risks include benign data races (`g_updates`), many globals, and forceful shutdown via `exit(1)` if the worker thread does not terminate promptly.

# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ui.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ui.cpp`
- Purpose: Provides pluggable UI callbacks for messages, progress, and user actions, with stderr fallback.
- Key symbols: `set_rt_ui_message`, `set_rt_ui_progress`, `rt_ui_message`, `rt_ui_progress`, `rt_ui_checkaction`.
- Dependencies/integration: Uses global `silent_mode`; renderer code calls these functions instead of writing directly to UI/console.
- Risks/study notes: Callback storage is global and unsynchronized; the fallback behavior is simple but sufficient for console runs.

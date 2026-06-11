# Research: sources/systemtap/task_finder.h

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/task_finder.h`
- Small interface header exposing task-finder/VMA tracker session toggles.
- Important symbols: `enable_task_finder`, `enable_vma_tracker`, `vma_tracker_enabled`.
- Integration role: lets tapsets request supporting runtime machinery without depending on `task_finder.cxx` internals.
- Risk is low; the header relies on `systemtap_session` being declared before inclusion.

# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/frame_missed.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/frame_missed.py`
Purpose: synthetic SurfaceFlinger missed-frame counter source. Important symbols: `PrevFrameMissed <display_id>|<0/1>` print events for displays `101` and `102`. Dependencies/integration: parsed by `android_surfaceflinger` metric for total/display-specific missed-frame counts and rates. Risks/study notes: sequence deliberately toggles states and repeats a missed state to verify transition accounting rather than raw sample count.

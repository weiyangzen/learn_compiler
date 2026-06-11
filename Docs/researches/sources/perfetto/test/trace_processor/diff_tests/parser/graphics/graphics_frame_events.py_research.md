# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/graphics_frame_events.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/graphics_frame_events.py`
Purpose: synthetic buffer-event trace used to build graphics frame slices across APP, GPU, SF, Display, and per-buffer tracks. Important symbols are the local `BufferEvent` enum and many deliberate malformed scenarios: missing buffer ID, missing type, missing acquire, missing queue with/without acquire, and reuse of the same buffer ID across layers. Integration role: this fixture is the input for SQL assertions over `gpu_track` and `frame_slice`. Study note: because buffer/layer/frame correlations are partial in several cases, parser behavior around placeholder frame numbers (`0`) and open-ended durations is part of the intended contract.

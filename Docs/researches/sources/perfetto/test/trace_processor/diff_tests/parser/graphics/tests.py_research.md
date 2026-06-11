# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests.py`
Purpose: umbrella graphics parser suite covering frame events, GPU memory totals, clock sync, frame-timeline expected/actual slices, power-mode jank labeling, V4L2, virtio-video, virtio-gpu, and `machine_id` injection on GPU tracks. Important dependencies are numerous synthetic fixtures in this directory, helper SQL files, and `TraceInjector` for adding `machine_id` to a trace category. Integration role: this is the main end-to-end contract for graphics-related parser tables (`gpu_track`, `frame_slice`, frame timeline slices, counters, flow). Risk/study note: the suite is broad but fixture-specific; a failure here often means a naming or scoping change rather than raw event loss.

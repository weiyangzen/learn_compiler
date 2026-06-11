# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/frame_timeline/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/frame_timeline/tests.py`
Purpose: binds the synthetic frame-timeline generator to the metric under test. Important symbols: `FrameTimeline.test_frame_timeline_metric`, `trace=Path('frame_timeline_metric.py')`, `Metric('android_frame_timeline_metric')`, expected golden `frame_timeline_metric.out`. Dependencies/integration: runs the Python trace generator as input, then compares metric output to a golden file. Risks/study notes: the comment narrows intended coverage to App Deadline Missed collection, so missing other jank classes here is deliberate.

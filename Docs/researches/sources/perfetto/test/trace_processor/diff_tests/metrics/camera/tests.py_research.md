# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/camera/tests.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/camera/tests.py`
- Purpose: small camera metric diff-test suite.
- Important symbols: `Camera(TestSuite)` with two tests for aggregated `android_camera` and unaggregated `android_camera_unagg`.
- Dependencies/integration: both tests use the same `camera-ion-mem-trace` data trace; suite is imported by `include_index.py`.
- Risks/study notes: inline expected textproto for the aggregated case shows the numeric contract the metric must preserve.

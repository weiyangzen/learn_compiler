# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/tests.py`
Purpose: umbrella suite for graphics-related metrics. Important symbols: `GraphicsMetrics(TestSuite)` with tests for `android_surfaceflinger`, `android_gpu`, `android_jank_cuj`, `display_metrics`, `android_hwcomposer`, `g2d`, and custom SQL around `total_layers` and `hwc_execution_spans`. Dependencies/integration: mixes Python-generated traces, `DataPath` assets, inline SQL, and golden files/protos. Risks/study notes: good entry point for what graphics metrics expose publicly; several tests are query-shape tests over metric-generated tables rather than only final proto output.

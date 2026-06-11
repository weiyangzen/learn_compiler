# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_surfaceflinger_layers.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_surfaceflinger_layers.py`
Purpose: parser/module tests for SurfaceFlinger layer snapshots, displays, layers, rect derivation, input rects, and raw-proto retention. Important symbols: tables `surfaceflinger_layers_snapshot`, `surfaceflinger_layer`, module tables `android_surfaceflinger_display`, `android_winscope_trace_rect`, `android_winscope_rect`, and many args like `screen_bounds.*`, `visibility_reason[*]`. Dependencies/integration: consumes `surfaceflinger_layers.textproto` and joins against Winscope geometry modules. Risks/study notes: one of the most schema-rich files in the set; it documents normalization rules for invalid bounds, group/depth assignment, visibility, spy windows, fill regions, display transforms, and placeholder/missing layers.

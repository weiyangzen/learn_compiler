# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_protovm_incremental_tracing.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_protovm_incremental_tracing.py`
Purpose: tests ProtoVM-based incremental tracing where transaction packets patch layer snapshots. Important symbols: table `surfaceflinger_layers_snapshot`, args `vsync_id` and `where`, and trace asset `protovm_incremental_tracing.textproto`. Dependencies/integration: parser/runtime feature test rather than a pure metric. Risks/study notes: visible assertions focus on patched timestamps plus persistence of untouched initial-state fields.

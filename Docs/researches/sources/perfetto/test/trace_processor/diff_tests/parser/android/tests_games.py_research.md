# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_games.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_games.py`
Purpose: parser test for Android game intervention lists. Important symbols: table `android_game_intervention_list`, per-package columns for current mode and standard/perf/battery mode support/downscale/ANGLE/fps. Dependencies/integration: pure `TextProto` parser coverage. Risks/study notes: repeated `game_mode_info` entries are flattened into mode-specific columns, so mode-number mapping is a contract point.

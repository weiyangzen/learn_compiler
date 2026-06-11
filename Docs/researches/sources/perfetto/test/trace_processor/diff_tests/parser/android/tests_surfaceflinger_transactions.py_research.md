# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_surfaceflinger_transactions.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_surfaceflinger_transactions.py`
Purpose: diff-test coverage for SurfaceFlinger transaction parsing and the `android.winscope.surfaceflinger` SQL module. It validates raw table population (`surfaceflinger_transactions`), arg flattening via `args`, derived transaction typing (`LAYER_CHANGED`, `DISPLAY_CHANGED`, `NOOP`, add/remove/destroy variants), and flag expansion in `android_surfaceflinger_transaction_flag`. Dependencies are the diff-test harness (`Path`, `Csv`, `DiffTestBlueprint`, `TestSuite`) plus the `args` table and Winscope module include. Main risk visible in source: `test_surfaceflinger_transaction_added_layer_args` is defined twice, so the later `DISPLAY_ADDED` version overwrites the earlier `LAYER_ADDED` test in Python class scope; that silently drops one intended assertion.

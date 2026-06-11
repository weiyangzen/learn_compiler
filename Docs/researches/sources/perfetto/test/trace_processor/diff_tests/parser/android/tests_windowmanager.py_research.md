# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_windowmanager.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_windowmanager.py`
Purpose: smoke-tests the `android.winscope.windowmanager` module by checking snapshot rows, flattened args, raw proto retention, container counts, and attached rectangle geometry. Important schema touched: `android_windowmanager`, `android_windowmanager_windowcontainer`, `android_winscope_trace_rect`, `android_winscope_rect`, and `android_winscope_transform`. Dependencies are Winscope SQL modules and `args`. Risk/study note: the rect query joins transform but only asserts `x/y/w/h`, so transform existence is being validated indirectly rather than by explicit transform fields.

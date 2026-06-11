# Research: sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_c_dynamic.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-constructor/test_ust_constructor_c_dynamic.py`
Purpose: validates C constructor/destructor tracepoint coverage for a dynamically linked test object. It combines common expected events with shared-object-specific expectations and skips if the app is absent under `NO_SHARED`.
Study notes: depends entirely on `ust_constructor_common.capture_trace()` and `validate_trace()`. Risk is expectation drift if the underlying test app changes constructor order or if shared builds are disabled.

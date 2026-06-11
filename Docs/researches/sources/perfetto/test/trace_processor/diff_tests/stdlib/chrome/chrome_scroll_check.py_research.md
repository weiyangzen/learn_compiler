# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_scroll_check.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_scroll_check.py`
Purpose: synthetic Chrome scroll trace generator for scroll-related stdlib tests.

- Builds a trace with `synth_common.create_trace()` and delegates event emission to `ChromeScrollHelper`.
- Generates four gestures: a normal scroll, a second scroll, a third overlapping scroll, and a fourth scroll missing `GestureScrollEnd`.
- Imports `ms_to_ns` but does not use it directly; timing conversion is handled by the helper.
- Integration role: provides deterministic event sequences to test scroll grouping logic, overlap handling, and incomplete-gesture behavior.
- Risks: semantics depend entirely on `gesture_scroll_id` sequencing and emitted event order.
- Study note: missing end events and overlap are intentional edge cases.

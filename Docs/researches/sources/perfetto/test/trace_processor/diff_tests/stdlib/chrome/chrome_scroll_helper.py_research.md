# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_scroll_helper.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_scroll_helper.py`
Purpose: small helper for emitting synthetic Chrome `EventLatency`-style scroll slices.

- Defines `ChromeScrollHelper` with mutable `id` and `gesture_id` counters.
- `begin`, `update`, and `end` wrap `trace.add_input_latency_event_slice(...)` with Chrome names `GestureScrollBegin`, `GestureScrollUpdate`, `GestureScrollEnd`.
- `update` exposes `gets_to_gpu=True` and always sets `is_coalesced=False`; `end` increments `gesture_id` after emission.
- Dependency: `synth_common.ms_to_ns` and a trace object implementing `add_input_latency_event_slice`.
- Integration role: shared utility for Chrome synthetic traces so tests can vary gesture shapes without duplicating slice-construction details.
- Risks: module-level `trace = synth_common.create_trace()` is unused noise; if copied elsewhere it could confuse readers.
- Study note: IDs increment per slice, while `gesture_id` increments per completed gesture.

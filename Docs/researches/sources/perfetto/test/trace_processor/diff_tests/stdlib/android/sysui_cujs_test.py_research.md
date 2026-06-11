# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/sysui_cujs_test.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/sysui_cujs_test.py`
Purpose: diff tests for SystemUI CUJ stdlib views.

- `SystemUICujs(TestSuite)` validates `android_sysui_jank_cujs` and `android_sysui_latency_cujs` from `android.cujs.sysui_cujs`.
- First two tests reuse an existing metric trace script and assert full row shapes, including process identity, slice metadata, state, UI thread, layer, and vsync bounds for jank CUJs.
- `test_android_sysui_latency_cujs_state` uses the local synthetic trace generator `latency_cujs_state_trace.py` to verify string-state mapping: `completed`, `canceled`, `timeout`.
- Dependencies: harness `Path`, CSV outputs, and the adjacent trace generator.
- Integration role: ties together synthetic input generation and stdlib view expectations for both jank-style (`J<...>`) and latency-style (`L<...>`) CUJs.
- Risks: heavy coupling to exact slice naming conventions and synthetic trace layout.
- Study note: this file clarifies that state inference for latency CUJs is tested independently from richer jank CUJ extraction.

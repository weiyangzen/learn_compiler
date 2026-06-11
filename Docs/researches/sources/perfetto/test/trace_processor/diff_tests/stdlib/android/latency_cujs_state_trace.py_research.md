# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/latency_cujs_state_trace.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/latency_cujs_state_trace.py`
Purpose: synthetic trace generator for SystemUI latency-CUJ state classification tests.

- Defines `SYSUI_PID=5000` and `SYSUI_UI_TID=5020`, builds a minimal trace via `synth_common.create_trace()`, package metadata, process/thread rows, and one ftrace packet.
- Emits three async atrace slices on the UI thread: `L<CUJ_COMPLETED>`, `L<CUJ_CANCELED>`, `L<CUJ_TIMEOUT>`. Cancellation and timeout are encoded by `add_atrace_instant_for_track(... buf="cancel"/"timeout")` on the matching track name.
- Dependency surface is tiny: `synth_common` for trace construction and `sys.stdout.buffer.write(...)` for serialized protobuf output.
- Integration role: used by `sysui_cujs_test.py` to validate how `android.cujs.sysui_cujs` derives `state` from atrace naming plus instant markers.
- Risks: test semantics are encoded in string literals and track-name matching; any stdlib parser rename or marker-format change will silently break expected state mapping.
- Study note: this file documents the minimal event pattern needed for latency CUJ state extraction.

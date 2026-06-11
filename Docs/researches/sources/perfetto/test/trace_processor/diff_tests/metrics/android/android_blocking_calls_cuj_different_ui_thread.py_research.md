# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_different_ui_thread.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_different_ui_thread.py`
- Purpose: synthetic trace for CUJ blocking-call attribution when the UI thread is not the main thread and may be inferred either from explicit markers or hardcoded legacy behavior.
- Important symbols: `setup_trace`, `setup_cujs`, helpers for expected/actual frame events and `add_choreographer_and_draw_frame`. Defines two CUJs with separate UI-thread tids and frame timeline/atrace markers.
- Dependencies/integration: relies heavily on `synth_common` track events, frame timeline events, and atrace helpers; consumed by the blocking-calls CUJ metric test.
- Risks/study notes: test correctness hinges on exact `#UIThread`, `FT#beginVsync`, `FT#layerId`, and `FT#endVsync` marker naming. It deliberately places a blocking slice on the wrong thread to ensure exclusion.

# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_doframe_depth.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_doframe_depth.py`
Purpose: synthetic graphics trace focused on nested `Choreographer#doFrame` depth and related draw/GPU slices. Important symbols: constants `PID`, `RTID`, helper builders like `add_main_thread_atrace_from_depth` and `add_frame_from_depth`, plus optional `resync` and GPU fence variants. Dependencies/integration: uses `synth_common`, process/thread/package descriptors, and atrace events to manufacture frames with depth 0..3. Risks/study notes: `add_gpu_thread_atrace` begins but does not end a slice in this snippet, so consumers must tolerate incomplete or intentionally simplified GPU modeling; also note the `65_00_000` timestamp typo-like literal is still valid Python (`6500000`) and may be intentional shorthand.

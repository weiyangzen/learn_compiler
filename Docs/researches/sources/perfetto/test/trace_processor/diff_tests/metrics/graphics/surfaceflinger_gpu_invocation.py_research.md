# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/surfaceflinger_gpu_invocation.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/surfaceflinger_gpu_invocation.py`
Purpose: synthetic trace for counting SurfaceFlinger GPU fence waits/invocations. Important symbols: main thread `Trace GPU completion fence N` slices, GPU completion thread `waiting for GPU completion N`, and one unmatched trace fence (`8`). Dependencies/integration: parsed by `android_surfaceflinger` metric into invocation counts and wait durations. Risks/study notes: overlapping and staggered fence waits test correlation logic; unmatched trace-fence events should not create bogus waits.

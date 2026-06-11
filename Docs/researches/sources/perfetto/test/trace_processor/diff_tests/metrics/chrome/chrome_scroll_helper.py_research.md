# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_scroll_helper.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_scroll_helper.py`
- Purpose: reusable helper class for generating Chrome scroll latency slices in synthetic traces.
- Important symbols: `ChromeScrollHelper.begin/update/end`, internal IDs `id` and `gesture_id`; `update` supports `gets_to_gpu=False` to model discarded events.
- Dependencies/integration: uses `synth_common.add_input_latency_event_slice` and `ms_to_ns`; consumed by `scroll_jank_gpu_check.py`.
- Risks/study notes: state increments after each event, so helper reuse assumes ordered event emission. It encodes the key test condition for GPU-visible vs discarded updates.

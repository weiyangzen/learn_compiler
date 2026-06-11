# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_jank_gpu_check.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/scroll_jank_gpu_check.py`
- Purpose: synthetic trace proving that scroll updates discarded before reaching GPU should not contribute to jank calculations.
- Important symbols: uses `ChromeScrollHelper` to emit two gestures, one with a janky GPU-visible update and one with a janky-duration update flagged `gets_to_gpu=False`.
- Dependencies/integration: consumed by Chrome scroll-jank tests; depends on `chrome_scroll_helper.py` and `synth_common`.
- Risks/study notes: this is a targeted behavioral fixture for a subtle exclusion rule.

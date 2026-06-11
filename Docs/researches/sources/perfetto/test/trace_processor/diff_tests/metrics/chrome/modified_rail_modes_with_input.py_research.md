# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_with_input.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_with_input.py`
- Purpose: RAIL-mode fixture combining VSyncs with input latency events.
- Important configuration: same VSync cadence as `modified_rail_modes.py`, plus `InputLatency::GestureScrollBegin` and `GestureScrollEnd` slices spanning part of the animation region.
- Dependencies/integration: extends the RAIL-mode scenario with user-input context via `synth_common`.
- Risks/study notes: meant to test interactions between animation cadence and input-derived foreground behavior.

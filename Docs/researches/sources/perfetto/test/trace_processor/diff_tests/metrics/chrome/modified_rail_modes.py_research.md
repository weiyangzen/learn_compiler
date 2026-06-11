# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes.py`
- Purpose: synthetic trace for modified Chrome RAIL-mode calculation with VSyncs and renderer/gpu activity.
- Important configuration: process tracks `1234`, `4567`, `7890`; GPU `VSync` slices at 60Hz-like cadence with skips/gaps; rail mode slices include response/load/idle/animation combinations.
- Dependencies/integration: uses `synth_common.add_rail_mode_slice`, `add_track_event_slice`, and Chrome metadata; intended for Chrome metric tests around adjusted foreground-idle transitions.
- Risks/study notes: comments describe the semantic edge case: skipped frames should not immediately return to foreground idle, but larger gaps should.

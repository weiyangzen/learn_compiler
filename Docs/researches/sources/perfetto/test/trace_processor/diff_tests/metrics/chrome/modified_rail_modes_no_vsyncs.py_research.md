# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_no_vsyncs.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_no_vsyncs.py`
- Purpose: control fixture for modified RAIL-mode behavior without any VSync guidance.
- Important configuration: only rail-mode slices for two tracks; no GPU track or input markers.
- Dependencies/integration: useful for testing fallback logic when frame cadence data is absent.
- Risks/study notes: expected behavior here should come solely from rail slices, making it a good baseline against VSync-driven variants.

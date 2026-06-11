# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_extra_long.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_extra_long.py`
- Purpose: variant of the modified RAIL-mode fixture where the trace is made extremely long.
- Important configuration: idle mode becomes open-ended (`dur=-1`) after 1s; an extra `VSync` at `s_to_ns(1000)` extends total trace duration beyond 10 minutes.
- Dependencies/integration: same `synth_common` rail-mode machinery as sibling fixtures.
- Risks/study notes: comment says the extra-long trace should cause the trace to be completely excluded, so this specifically tests cutoff/validity heuristics.

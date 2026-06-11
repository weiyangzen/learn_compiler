# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_long.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/modified_rail_modes_long.py`
- Purpose: long-gap RAIL-mode fixture ensuring mode extension is bounded by process activity rather than total trace end.
- Important configuration: same open-ended idle mode as above, but the extra event is only at 25s.
- Dependencies/integration: sibling of other modified-rail fixtures.
- Risks/study notes: isolates “long but not too long” behavior distinct from the 1000s exclusion case.

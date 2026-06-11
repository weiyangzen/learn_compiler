# Research: sources/mold/test/arch-arm-exidx-sentinel.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-arm-exidx-sentinel.sh`
Validates ARM unwind table sentinel/exidx handling by comparing `_etext` against `readelf --unwind` output ending in `cantunwind`. Integration role is ARM-specific synthetic unwind section correctness.

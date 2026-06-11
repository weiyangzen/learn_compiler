# Research: sources/mold/test/arch-x86_64-tbss-only.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-tbss-only.sh`
Checks TLS segment layout when TBSS is present alongside a large aligned regular data section. `readelf` must show matching file/memory skew for the TLS segment, covering TBSS overlap logic in address assignment.

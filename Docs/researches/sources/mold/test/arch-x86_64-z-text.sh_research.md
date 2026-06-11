# Research: sources/mold/test/arch-x86_64-z-text.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-z-text.sh`
PIE textrel smoke test. Runtime should still succeed, and `readelf --dynamic` must show `TEXTREL` flags. It covers textrel marking rather than rejection.

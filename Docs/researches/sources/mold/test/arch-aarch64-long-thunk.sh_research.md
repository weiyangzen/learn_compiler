# Research: sources/mold/test/arch-aarch64-long-thunk.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-aarch64-long-thunk.sh`
AArch64 functional test for long-range branching and section-start-driven layout extremes, including large code model PIE cases. Calls between `.low` and `.high` must still execute in the expected order, implying range-extension thunking or equivalent long-call handling works. It covers address assignment plus thunk integration.

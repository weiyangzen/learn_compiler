# Research: sources/llvm-project/llvm/test/MC/ARM/ras-extension.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ras-extension.s`
Feature-gating test for the Reliability, Availability, Serviceability `esb` instruction. ARM and Thumb with `+ras` or thumbv8.1m.main should encode successfully, while `thumbv8m` without the feature should fail. Its role is compact but important feature plumbing coverage.

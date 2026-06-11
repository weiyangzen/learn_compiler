# Research: sources/mold/test/arch-x86_64-gnu-retain.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-gnu-retain.sh`
Tests `SHF_GNU_RETAIN` behavior under `-gc-sections`. A retained `.text.foo` must survive GC; the same section without retain must be dropped. This maps to flag stripping/preservation in output section creation.

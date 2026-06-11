# Research: sources/mold/test/arch-x86_64-execstack-if-needed.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-execstack-if-needed.sh`
Verifies `-z execstack-if-needed` behavior. An object with executable `.note.GNU-stack` should normally produce `GNU_STACK RW`, but with the option it should become `RWE`. This covers stack-note policy.

# Research: sources/mold/test/arch-x86_64-warn-execstack.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-warn-execstack.sh`
Diagnostic test for executable stack requirements. Linking an object with executable `.note.GNU-stack` should print a warning about executable stack or possible segfault risk.

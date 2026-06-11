# Research: sources/mold/test/abs-error.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/abs-error.sh`
Regression for PIE text relocations against an absolute assembler symbol on several non-excluded targets. It expects link failure with a diagnostic telling the user to recompile with `-fPIC`. This covers relocation-policy enforcement; risk is accepting invalid absolute relocations into PIEs.

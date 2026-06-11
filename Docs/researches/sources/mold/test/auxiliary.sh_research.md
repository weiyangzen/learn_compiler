# Research: sources/mold/test/auxiliary.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/auxiliary.sh`
Tests `-auxiliary`/`-f` handling for shared objects. The produced DSO must carry `Auxiliary library` entries, using these options without `-shared` must fail, and `-fuse-ld` must be ignored. This covers option parsing and dynamic tag emission.

# Research: sources/mold/test/copyrel-norelro.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/copyrel-norelro.sh`
Ensures read-only imported data from a RELRO section goes to `.copyrel.rel.ro` under `-z relro` but not under `-z norelro`. This maps directly to the `scan_relocations` choice between `copyrel` and `copyrel_relro`.

# Research: sources/mold/test/copyrel-relro.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/copyrel-relro.sh`
Runtime test that `const` imported data copyrel becomes read-only while ordinary imported data stays writable. A SIGSEGV on writing `readonly` confirms RELRO placement is effective.

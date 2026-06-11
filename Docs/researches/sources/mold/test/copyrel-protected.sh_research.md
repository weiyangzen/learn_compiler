# Research: sources/mold/test/copyrel-protected.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/copyrel-protected.sh`
Negative test that protected symbols cannot get copy relocations. Linking a non-PIE executable against a protected `foo` in a DSO must fail with the expected message, protecting ABI semantics.

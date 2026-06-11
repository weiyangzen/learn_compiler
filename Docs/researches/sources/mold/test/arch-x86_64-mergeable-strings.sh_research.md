# Research: sources/mold/test/arch-x86_64-mergeable-strings.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-mergeable-strings.sh`
ALLOC mergeable-string variant. Runtime uses interior pointers into merged string storage, and `readelf -sW` confirms symbol `foo` still exists, covering merged string fragments and symbol anchoring.

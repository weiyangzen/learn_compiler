# Research: sources/mold/test/arch-x86_64-large-bss.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-large-bss.sh`
Large-code-model BSS spacing test. Two ~3 GiB arrays in separate objects must end up ordered with the expected distance, covering huge-section layout/address arithmetic.

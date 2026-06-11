# Research: sources/mold/test/arch-x86_64-section-alignment.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-section-alignment.sh`
Confirms linker preserves high alignment requirements and header alignment. `__ehdr_start`-based ELF header fields and an `aligned(8192)` variable must all satisfy expected moduli, covering section/header offset assignment.

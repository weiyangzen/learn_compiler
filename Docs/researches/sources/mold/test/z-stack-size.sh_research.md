# Research: sources/mold/test/z-stack-size.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-stack-size.sh`
Purpose: verifies `-z stack-size=...` sets GNU_STACK size. Important symbols/config: executable’s `GNU_STACK` program header must show `0x900000 RW`. Dependencies/integration: stack segment metadata. Risks/study notes: does not inspect runtime RLIMIT behavior, only ELF header contents.

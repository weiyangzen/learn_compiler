# Research: sources/mold/test/execstack.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/execstack.sh`
Purpose: tests `-z execstack` and `-z noexecstack` handling for `GNU_STACK`. Important symbols/config: executable segment flags should switch between `RWE` and `RW`, with default non-exec stack. Dependencies/integration: ELF program-header metadata regression. Risks/study notes: option ordering is explicit: later `-z,noexecstack` wins.

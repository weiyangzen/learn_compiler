# Research: sources/mold/test/stt-common.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/stt-common.sh`
Purpose: checks handling of ELF `STT_COMMON` symbols from assembler with `--elf-stt-common=yes`. Important symbols/config: common `foo`/`bar`, defined `baz`; final runtime prints `0 5 42` and output contains a `.common` `NOBITS` section. Dependencies/integration: common-symbol resolution plus section materialization. Risks/study notes: good ABI-level coverage beyond compiler-default common handling.

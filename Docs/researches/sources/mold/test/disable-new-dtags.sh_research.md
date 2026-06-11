# Research: sources/mold/test/disable-new-dtags.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/disable-new-dtags.sh`
Purpose: verifies RUNPATH/RPATH selection under new-dtags flags. Important symbols/config: `-rpath=/foo` defaults to `RUNPATH`; `-enable-new-dtags` stays `RUNPATH`; `-disable-new-dtags` yields `RPATH`. Dependencies/integration: tests dynamic tag policy bits. Risks/study notes: useful when matching GNU ld behavior for legacy loaders.

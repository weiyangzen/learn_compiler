# Research: sources/mold/test/section-start.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/section-start.sh`
Purpose: tests `--section-start` for assigning absolute addresses to named sections. Important symbols/config: functions in `.fn1`/`.fn2` should print their own addresses matching assigned starts under two orderings, and PT_LOADs must remain sorted by `p_vaddr`. Dependencies/integration: direct section-placement control plus segment sorting. Risks/study notes: skipped on PPC64 and LoongArch due to ABI/range issues.

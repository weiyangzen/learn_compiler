# Research: sources/mold/test/arch-arm-thm-jump19.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-arm-thm-jump19.sh`
Checks Thumb wide conditional branch relocation resolution. An input `beq foo-2` assembled as `beq.w` must resolve to `baz` after linking. This covers Thumb branch retargeting without range corruption.

# Research: sources/mold/test/arch-x86_64-empty-mergeable-section.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-empty-mergeable-section.sh`
Regression for empty mergeable sections. Linking an object with an empty `aMS` string section and one with real strings must keep `.rodata.str1.1` flagged as mergeable strings (`AMS`) and not degrade flags. This covers merged-section metadata stability.

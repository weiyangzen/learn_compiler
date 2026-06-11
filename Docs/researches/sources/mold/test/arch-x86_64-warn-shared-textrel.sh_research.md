# Research: sources/mold/test/arch-x86_64-warn-shared-textrel.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-warn-shared-textrel.sh`
Checks warning paths when creating a shared object with text relocations. Expected diagnostics include both the offending relocation in a read-only section and the final `DT_TEXTREL` warning.

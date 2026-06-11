# Research: sources/mold/test/arch-arm-range-extension-thunk.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-arm-range-extension-thunk.sh`
Runtime ARM/Thumb interworking and range-extension test at two optimization levels. Distant `.low` and `.high` functions compiled in different ISA modes must still call through correctly, stressing thunk generation and mode switching.

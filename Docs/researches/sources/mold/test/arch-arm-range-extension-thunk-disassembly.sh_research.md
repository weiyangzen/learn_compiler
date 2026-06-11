# Research: sources/mold/test/arch-arm-range-extension-thunk-disassembly.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-arm-range-extension-thunk-disassembly.sh`
ARM disassembly regression for generated thunks between distant `.low`/`.high` sections. It specifically expects the thunk body to contain `bx pc` and `add pc, ip, pc`, so it checks instruction sequence shape, not just existence.

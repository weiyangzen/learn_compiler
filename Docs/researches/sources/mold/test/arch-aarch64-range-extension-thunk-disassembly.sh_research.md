# Research: sources/mold/test/arch-aarch64-range-extension-thunk-disassembly.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-aarch64-range-extension-thunk-disassembly.sh`
AArch64 disassembly-level check that a thunk symbol like `fn1$thunkN` is emitted when `.low` and `.high` are forced apart. This is targeted structural coverage for thunk naming/presence, complementing runtime tests.

# Research: sources/mold/test/arch-x86_64-emulation-deduction.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-emulation-deduction.sh`
Checks that mold can infer x86-64 emulation from an input object when `-m` is omitted. `readelf` on the output must report x86-64; this covers the `redo_main`/target-deduction path.

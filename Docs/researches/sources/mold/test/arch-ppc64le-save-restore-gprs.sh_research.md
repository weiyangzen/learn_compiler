# Research: sources/mold/test/arch-ppc64le-save-restore-gprs.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-ppc64le-save-restore-gprs.sh`
Sanity check that PPC64LE save/restore helper symbols like `_savegpr0_14` are emitted/discoverable in the output. This maps to `PPC64SaveRestoreSection` and synthetic labels from `passes.cc`.

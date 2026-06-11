# Research: sources/systemtap/initscript/99stap/check.in

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/initscript/99stap/check.in`
Purpose: dracut module `check` helper deciding whether the SystemTap initramfs module should be included. It sources `params.conf`, requires `ONBOOT_SCRIPTS` to be non-empty, and otherwise returns `255` so the module is only added when explicitly requested. Integration role: prevents accidental inclusion during generic initramfs rebuilds.

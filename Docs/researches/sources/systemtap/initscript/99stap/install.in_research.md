# Research: sources/systemtap/initscript/99stap/install.in

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/initscript/99stap/install.in`
Purpose: dracut install helper that stages `staprun`, `stapio`, compiled `.ko` scripts, copied params, and the boot hook into the initramfs. Dependencies are dracut helper functions (`dracut_install`, `inst`, `inst_simple`, `inst_hook`) and variables sourced from `params.conf`. Risk/study note: it assumes cached kernel modules named in `ONBOOT_SCRIPTS` already exist under `CACHE_PATH`.

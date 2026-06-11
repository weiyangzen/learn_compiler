# Research: sources/systemtap/initscript/systemtap.in

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/initscript/systemtap.in`
Purpose: full SysV-style service manager for compiling, starting, stopping, status-checking, cleaning, and embedding SystemTap scripts into initramfs. Important symbols/configuration are the config file loading, script discovery/validation, dependency sorting (`sort_dependency`), cache validation/compilation (`check_cache`, `compile_script`), runtime option normalization (`get_run_opts`), dracut integration (`update_dracut`, `onboot`), and PID/module status management; dependencies are `stap`, `staprun`, `uname`, `lsmod`, `dracut`, shell utilities, and `/proc/systemtap`. Integration role: this is the operational orchestration layer between `.stp` scripts, cached `.ko` modules, background execution, and boot-time packaging. Risks/study notes: widespread unquoted expansions, `eval`, and `getopt` parsing make option safety subtle; module-running detection relies on `lsmod`/pidfiles, and cache freshness is based on file mtimes plus saved `uname -a` and option strings.

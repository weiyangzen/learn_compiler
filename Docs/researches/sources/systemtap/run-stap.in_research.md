# Research: sources/systemtap/run-stap.in

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/run-stap.in`
Shell wrapper that resolves source/build directories, exports `SYSTEMTAP_TAPSET`, `SYSTEMTAP_RUNTIME`, `SYSTEMTAP_STAPDYN`, `SYSTEMTAP_STAPRUN`, and execs built `stap` or `gdb --args` when `DEBUG_STAP` is set. It integrates development/build-tree execution and depends on Autoconf substitutions. Risk is mostly environment sensitivity and shell quoting simplicity.

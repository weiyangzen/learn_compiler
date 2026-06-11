# Research: sources/lttng-tools/configure.ac

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/configure.ac`
Autotools entry point for the whole tree: it selects C99/C++11 toolchains, warning/optimization flags, pthread/libtool behavior, host/arch/OS feature gates, and emits `config.h`, substituted variables, and the long `AC_CONFIG_FILES` makefile list. Important outputs are the many `CONFIG_*`, `VERSION_*`, default timer/port/channel constants, `AM_CONDITIONAL`s for binaries/tests/extras/docs, and dependency probes for `popt`, `libxml2`, `liburcu`, optional `kmod`, `lttng-ust`, Java/Python tooling, coverage, and manpage generation. Integration-wise this is the build policy root; main risks are option coupling, manual duplication of defaults and command descriptions into preprocessor space, in-place `m4/libtool.m4` rewriting, and platform-specific auto-disables that can silently change what gets built.

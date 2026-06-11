# Research: sources/lttng-tools/src/bin/lttng-sessiond/Makefile.am

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/Makefile.am`
- Purpose: defines how `lttng-sessiond` and its internal common library are built under Automake.
- Important configuration: `liblttng-sessiond-common.la` aggregates most sessiond implementation units; `HAVE_LIBLTTNG_UST_CTL` gates UST-specific sources and libs; `EMBED_HELP` adds generated manpage includes; `INSTRUMENT_LTTNG_SESSIOND` adjusts link/CXX flags for UST instrumentation.
- Dependencies: extensive linkage against internal common libraries (`libcommon-gpl`, `librelayd`, `libhealth`, etc.), `URCU_LIBS`, `KMOD_LIBS`, and optionally `UST_CTL_LIBS`.
- Integration role: this file is the authoritative build manifest for the session daemon binary and shows which source sets are optional vs always compiled.
- Risks and study notes: build behavior changes materially with `HAVE_LIBLTTNG_UST_CTL`; when tracing a symbol’s availability, check whether its translation unit is in the unconditional or conditional source list.

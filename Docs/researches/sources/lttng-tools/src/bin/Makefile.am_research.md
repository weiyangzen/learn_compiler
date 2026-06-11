# Research: sources/lttng-tools/src/bin/Makefile.am

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/Makefile.am`
Purpose: conditionally selects which binaries are built. Symbols/config: `BUILD_BIN_LTTNG*` conditionals appending subdirectories. Depends on configure-generated Automake conditionals. Integration role: binary enablement switchboard. Risks/study notes: missing conditionals upstream will silently skip binaries here.

# Research: sources/lttng-tools/src/bin/lttng-crash/Makefile.am

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-crash/Makefile.am`
Purpose: defines the `lttng-crash` utility build. Symbols/config: `INSTALL_BIN_PATH` CPP define, optional embedded-manpage include path, `bin_PROGRAMS`, `LDADD` on common/config/version libs. Depends on `EMBED_HELP` conditional and internal libraries. Integration role: builds the crash-trace extraction/viewing tool. Risks/study notes: compile-time embed-help path must match generated manpage header location.

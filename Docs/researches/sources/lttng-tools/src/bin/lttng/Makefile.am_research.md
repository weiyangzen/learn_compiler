# Research: sources/lttng-tools/src/bin/lttng/Makefile.am

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng/Makefile.am`
- Purpose: Automake definition for building the `lttng` CLI binary.
- Important symbols/configuration: sets `INSTALL_BIN_PATH`, conditionally includes embedded help headers, lists `lttng_SOURCES`, and links against `liblttng-ctl`, several common internal libs, `argpar`, and `popt`.
- Dependencies/integration: `INSTRUMENT_LTTNG_CLIENT` adds `UST_CFLAGS` and `DL_LIBS`, indicating optional self-instrumentation support in the client binary.
- Risks/study notes: source ordering shows command split by subcommand file; build behavior depends on feature toggles `EMBED_HELP` and `INSTRUMENT_LTTNG_CLIENT`.

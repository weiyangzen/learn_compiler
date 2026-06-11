# Research: sources/lttng-tools/src/bin/lttng-relayd/Makefile.am

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/Makefile.am`
Purpose: defines the `lttng-relayd` build and source inventory. Symbols/config: `INSTALL_BIN_PATH`, `INSTALL_LIB_PATH`, optional embedded help, long source list, `LDADD` against URCU and many internal libs, optional instrumentation flags. Depends on numerous relayd translation units plus internal comm/health/testpoint/tracepoint libs. Integration role: links the relay daemon responsible for remote trace reception/live viewing. Risks/study notes: source list itself shows protocol-versioned command parsers and many stateful subsystems.

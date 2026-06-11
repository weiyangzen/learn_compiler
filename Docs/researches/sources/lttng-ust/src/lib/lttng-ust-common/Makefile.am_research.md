# Research: sources/lttng-ust/src/lib/lttng-ust-common/Makefile.am

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/Makefile.am`
Builds `liblttng-ust-common.la` from shared runtime pieces: clock/getcpu override support, fd tracking, UST-flavored URCU, and cancel-state helpers. Key dependencies are `src/common/libcommon.la` and `$(DL_LIBS)`; versioning is explicit via `$(LTTNG_UST_LIBRARY_VERSION)`, so this library is intended as a reusable internal/common ABI component.

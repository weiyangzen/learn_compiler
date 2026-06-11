# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/gdb_helper.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/gdb_helper.py`
Purpose: GDB-side Python helpers used by stall-buffer tests to discover LTTng testpoint symbols in loaded binaries and place breakpoints on all matching variants. It bridges symbol-level testpoints to runtime inferior control.
Study notes: key functions are `list_testpoints`, `get_testpoints`, `install_breakpoint_commands`, and `break_testpoint`; symbol discovery shells out to `nm | grep`. Risks: shell command parsing is Unix-tool dependent, and testpoint caching by PID can go stale if objfiles change after attach.

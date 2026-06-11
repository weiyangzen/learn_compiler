# Research: sources/systemtap/testsuite/systemtap.printf/print_user_buffer.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.printf/print_user_buffer.c`
Simple userspace producer for buffer-printing tests: writes `"foobar\n"` and then a two-byte buffer containing NUL plus newline to stdout. The interesting part is the second write, which exercises handling of embedded NULs in user buffers. Dependencies are only `write(2)`/`unistd.h`; integration role is deterministic probe input rather than business logic.

# Research: sources/systemtap/testsuite/systemtap.syscall/futimes.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/futimes.c`
Covers legacy and newer timestamp-setting syscalls: `utime`, `utimes`, `futimesat`, and `utimensat`, all via raw `syscall`. It builds `timeval`, `timespec`, and `utimbuf` examples, including `UTIME_NOW`/`UTIME_OMIT`, then invalid pointer/flag variants. Integration role is time-structure pretty-print coverage across multiple historical APIs.

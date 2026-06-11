# Research: sources/systemtap/testsuite/systemtap.syscall/flock.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/flock.c`
Simple `flock(2)` exerciser. It creates a temp file, acquires/releases shared and exclusive locks, then probes invalid fd and invalid operation handling. Study notes: the fixture intentionally remarks that `flock(fd, -1)` effectively behaves like `LOCK_SH`, so it unlocks afterward to leave state clean.

# Research: sources/systemtap/testsuite/systemtap.syscall/chroot.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/chroot.c`
Minimal `chroot` coverage with `mlockall` and two calls: `"/tmp"` and bad pointer. Purpose is argument pretty-printing and fault reporting, not actual root change success. Risk is permission sensitivity, but the test expects failure.

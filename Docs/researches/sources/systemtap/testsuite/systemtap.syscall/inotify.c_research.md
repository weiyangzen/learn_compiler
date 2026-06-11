# Research: sources/systemtap/testsuite/systemtap.syscall/inotify.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/inotify.c`
Coverage for `inotify_init`, `inotify_init1`, `inotify_add_watch`, and `inotify_rm_watch`. It performs one normal watch cycle on `/tmp`, then invalid fd/path/mask and bad init flags, with comments about large flag strings on 32-bit kernels. Study notes: useful for event-mask pretty-printing and syscall aliasing between `inotify_init` and `inotify_init1(0)`.

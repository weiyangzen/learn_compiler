# Research: sources/systemtap/testsuite/systemtap.syscall/lxattr.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/lxattr.c`
Path-based extended attribute sibling to `fxattr.c`, covering `lsetxattr`, `lgetxattr`, `llistxattr`, and `lremovexattr`. It uses the same ASCII/binary payload strategy with endian-sensitive expected strings, but operates on paths rather than fds and avoids following symlinks by API contract. Study notes: this is another good endian/size formatting fixture.

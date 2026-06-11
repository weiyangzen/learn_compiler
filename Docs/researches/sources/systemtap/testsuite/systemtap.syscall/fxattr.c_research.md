# Research: sources/systemtap/testsuite/systemtap.syscall/fxattr.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/fxattr.c`
File-descriptor-based extended attribute coverage. It creates a file, writes both ASCII and binary xattrs (`array` shows endian-sensitive rendering), then exercises `fgetxattr`, `flistxattr`, and `fremovexattr` plus a standard set of invalid fd/name/value/size/flags cases. Study notes: endian-conditional expected strings are the ABI-sensitive part here.

# Research: sources/systemtap/testsuite/systemtap.syscall/file_setattr.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/file_setattr.c`
Sibling to `file_getattr.c` for `file_setattr`, with the same locally defined `struct file_attr` and syscall wrapper. After failure cases, it writes a small attribute struct `{..., fa_cowextsize = 1}` to a test file and expects success. Integration role is new-filesystem-attribute ABI coverage; risk is kernel/filesystem-specific support.

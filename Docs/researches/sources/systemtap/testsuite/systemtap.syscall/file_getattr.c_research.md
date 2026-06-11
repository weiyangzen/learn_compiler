# Research: sources/systemtap/testsuite/systemtap.syscall/file_getattr.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/file_getattr.c`
Coverage for newer `file_getattr`, guarded by `__NR_file_getattr` and using a local `struct file_attr` copy. It tests invalid combined arguments, missing file, null pointers, zero `usize`, and one successful fetch on a prepared file. Study notes: this is forward-looking syscall coverage tied to newer kernel headers, so presence checks matter.

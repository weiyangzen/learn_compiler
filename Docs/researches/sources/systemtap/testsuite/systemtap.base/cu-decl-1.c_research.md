# Research: sources/systemtap/testsuite/systemtap.base/cu-decl-1.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/cu-decl-1.c`
- Front TU using an incomplete `struct foo` and external `get_foo`.
- Integration role: tests CU/type declaration handling where a TU only sees a forward declaration.
- Study note: `print(struct foo*)` only prints the pointer, so no definition is needed locally.

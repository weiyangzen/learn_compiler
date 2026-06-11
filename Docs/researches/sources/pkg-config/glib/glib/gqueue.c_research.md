# Research: sources/pkg-config/glib/glib/gqueue.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gqueue.c`
Implements `GQueue` as a double-ended queue layered directly on `GList`, maintaining `head`, `tail`, and `length`. The file covers allocation/init/clear, push/pop at both ends and by index, sorted insert, shallow copy, search, unlink/delete of raw links, and helper wrappers around `GList` operations. Dependencies are mainly `glist`, `gslice`, and test/assert utilities. Risks/study notes: correctness depends on preserving link ownership invariants (`push_*_link` requires a detached single node), and many operations are linear-time because the backing structure is a doubly linked list, not a ring buffer.

# Research: sources/systemtap/testsuite/systemtap.clone/dtrace_clone.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.clone/dtrace_clone.c`
- Purpose/integration: nested `clone()` test harness; `main` allocates stacks, emits probe points around parent/child creation, and `uprobes_ns_child1` spawns `uprobes_ns_child2`.
- Key points/risks/study: depends on Linux `clone`, wait APIs, generated probe headers, and optional `CLONE_NEWPID`; probe guards are forced on when semaphores are unavailable; note the use of GCC-style `void*` pointer arithmetic for stack tops and the mix of `CLONE_VM|CLONE_FILES|CLONE_FS`, which makes child execution tightly shared.

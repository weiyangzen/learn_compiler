# Research: sources/systemtap/testsuite/systemtap.clone/dtrace_vfork_parent.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.clone/dtrace_vfork_parent.c`
- Purpose/integration: `vfork()+execve()` variant of the parent harness, with probes around parent creation, observed child PID, and finish.
- Key points/risks/study: same semaphore fallback pattern as the `fork` version; because this uses `vfork`, the child path must stay minimal before `execve`/`_exit`, which matches the visible implementation.

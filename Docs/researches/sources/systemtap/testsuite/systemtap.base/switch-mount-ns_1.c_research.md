# Research: sources/systemtap/testsuite/systemtap.base/switch-mount-ns_1.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/switch-mount-ns_1.c`
- Purpose/integration: long-running userspace target for mount-namespace switching tests; `main` loops 20,000 times, sleeps 1 ms, and calls `foo()`.
- Key points/risks/study: `foo()` is `noinline`, giving a stable symbol/probe site; dependency is just `usleep`; the loop length makes the process observable long enough for external namespace manipulation scripts.

# Research: sources/systemtap/testsuite/systemtap.context/systemtap_test_module1.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.context/systemtap_test_module1.c`
- Purpose/integration: kernel module 1 in a two-module context test; `/proc/stap_test_cmd` accepts command bytes that call exported functions from module 2 with different argument types.
- Key points/risks/study: depends on procfs, uaccess, and external symbols `yyy_*`; `stm_write_cmd` is the dispatch core and `proc_ops` is used directly; integration role is to trigger probeable contexts from userspace without relying on unstable kernel internals.

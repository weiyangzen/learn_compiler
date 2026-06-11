# Research: sources/systemtap/testsuite/systemtap.context/uprobe_uaddr_mark.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.context/uprobe_uaddr_mark.c`
- Purpose/integration: minimal userspace SDT marker target; `main` emits `STAP_PROBE(testsuite, uprobe_uaddr_mark)`.
- Key points/risks/study: depends only on `sys/sdt.h`; this is a pure marker-address fixture with no surrounding logic.

# Research: sources/systemtap/testsuite/systemtap.base/tls2_.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/tls2_.c`
- Purpose/integration: auxiliary TLS printer used when TLS variables are extern-defined; `increase_tls_worker()` prints `tls`, `tls1`, and `tls2` at label `stp_probe`.
- Key points/risks/study: depends on extern `__thread` symbols from sibling translation units; like `tls1_.c`, it returns `void*` without an explicit return and prints `unsigned long` with `%d`, so it is a debug-info/probe target, not strict warning-clean code.

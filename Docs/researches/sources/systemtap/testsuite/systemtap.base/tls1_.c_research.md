# Research: sources/systemtap/testsuite/systemtap.base/tls1_.c

Source group: `group-007668-07870da5c1fc`
Grouped report: `Docs/researches/groups/group-007668-07870da5c1fc_research.md`

## `sources/systemtap/testsuite/systemtap.base/tls1_.c`
- Purpose/integration: TLS worker implementation; updates `tls1`/`tls2`, optionally calls `increase_tls_worker()`, then prints values at label `stp_probe`.
- Key points/risks/study: `EXTERN_TLS` selects external vs TU-local TLS symbols; integrates with `tls1.c` and optionally `tls2_.c`; risks include missing explicit return from a `void*` function and `%d` format specifiers for `unsigned long` TLS values.

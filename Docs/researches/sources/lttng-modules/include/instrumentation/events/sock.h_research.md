# Research: sources/lttng-modules/include/instrumentation/events/sock.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/sock.h`
- Purpose: traces socket receive-queue pressure and protocol buffer-limit overruns.
- Important symbols: `sock_rcvqueue_full`, `sock_exceed_buf_limit`.
- Version/config logic: `sock_exceed_buf_limit` has three variants: `4.19+` includes `kind`, read/write mem accounting, and `refcount_read`; `4.15+` keeps a reduced form; older kernels read `prot->sysctl_rmem[0]` directly.
- Dependencies: `net/sock.h`, `struct sock`, `struct proto`, helpers `sk_get_rmem0`, `sk_get_wmem0`, `atomic_read`, `refcount_read`.
- Integration role: network memory-pressure visibility for per-socket and per-protocol throttling/debugging.
- Risks/study notes: relies on internal memory-accounting fields that have changed over time; version guards are central to keeping field access valid.

# Research: sources/lttng-modules/include/instrumentation/events/udp.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/udp.h`
- Purpose: traces UDP receive-queue failures with different fidelity depending on kernel support.
- Important symbols: optional enum `lttng_sk_family`; event `udp_fail_queue_rcv_skb`.
- Version/config logic: `6.10+`/selected RHEL kernels use `(rc, sk, skb)` and expose source/dest ports plus family; older kernels only expose `(rc, sk)` and local port `inet_num`.
- Dependencies: `linux/udp.h`, `udp_hdr(skb)`, `ntohs`, `inet_sk(sk)`, socket family constants `AF_INET`/`AF_INET6`.
- Integration role: compatibility wrapper around UDP drop/error instrumentation, with explicit note that richer IP header fields are not extracted here.
- Risks/study notes: newer path intentionally omits source/destination IPs even though upstream may provide them; consumers needing full packet context should correlate with `net` tracepoints.

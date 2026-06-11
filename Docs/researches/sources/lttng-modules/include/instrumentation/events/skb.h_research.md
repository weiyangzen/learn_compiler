# Research: sources/lttng-modules/include/instrumentation/events/skb.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/skb.h`
- Purpose: instruments `sk_buff` free/consume paths and one data-copy path.
- Important symbols: optional enum `skb_drop_reason`; mapped events `kfree_skb -> skb_kfree`, `consume_skb -> skb_consume`; event `skb_copy_datagram_iovec`.
- Version/config logic: `kfree_skb` signatures vary from `(skb, location)` to `(skb, location, reason)` to `(skb, location, reason, rx_sk)`; `consume_skb` gains `location` on newer kernels; enum coverage differs for mainline vs RHEL backports.
- Dependencies: `linux/skbuff.h`, `linux/netdevice.h`, kernel-version macros, network-endian protocol field extraction from `skb->protocol`.
- Integration role: hooks packet lifecycle drop/free points and preserves raw addresses for correlation with network stack traces.
- Risks/study notes: enum definitions are partial snapshots of upstream `skb_drop_reason`; if kernels add reasons outside the listed set, trace decoding may become incomplete.

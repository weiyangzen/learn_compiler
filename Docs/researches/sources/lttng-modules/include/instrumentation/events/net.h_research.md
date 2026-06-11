# Research: sources/lttng-modules/include/instrumentation/events/net.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/net.h`
- Purpose: Rich network tracepoints for TX/RX plus embedded protocol header metadata for skb-based device events.
- Important symbols/configuration: Inline helpers detect network/transport header presence and classify IPv4/IPv6/TCP/UDP/ICMP; under `LTTNG_CREATE_FIELD_METADATA` the file defines static metadata trees for nested variant fields, then `net_dev_template` emits a typed variant `network_header`.
- Dependencies/integration: Deeply tied to `sk_buff`, protocol headers, endianness helpers, and LTTng custom field machinery; event instances cover `net_dev_queue`, `netif_receive_skb`, `netif_rx`, GRO entry/exit, and skb list receive points.
- Risks/study notes: This is one of the most metadata-complex headers in the set; study the split between compile-time field metadata and runtime copy code, and watch kernel-version additions such as receive-exit events after 5.0.

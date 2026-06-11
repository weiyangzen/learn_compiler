# Research: sources/perfetto/protos/perfetto/metrics/android/network_metric.proto

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/network_metric.proto`
Purpose: captures device/network-stack throughput plus softirq-related runtime metrics. Key symbols: reusable `PacketStatistic`; `Rx`/`Tx` per device; `NetRxActionStatistic`, `NetTxActionStatistic`, `IpiActionStatistic`; top-level fields for retransmission and `kfree_skb` rates. Dependencies/integration: standalone Android metric exposed as `TraceMetrics.android_netperf`; structure is designed for both total and per-core reporting. Risks/study notes: the schema mixes nanoseconds, milliseconds, kHz, kbit/s, and stringified ratios (`gro_aggregation_ratio`), so unit handling is consumer-sensitive.

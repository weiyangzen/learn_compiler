# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_netperf.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_netperf.sql`
Builds a full Android network-performance proto from raw packet counters, networking slices, and CPU-frequency spans. Key objects are `rx_packets`, `tx_packets`, per-device/per-core traffic views, `net_rx_actions`/`net_tx_actions`/`ipi_actions`, `cpu_freq_view`, `cpu_freq_*_action_per_core`, and final `android_netperf_output`; dependencies include `counter`, `slice`, `track`, `EXTRACT_ARG`, `trace_end()`, `SPAN_LEFT_JOIN`, and `AndroidNetworkMetric_*` proto builders. Integration role is top-level netperf reporting with device traffic, GRO ratio, retransmission/kfree rates, and NET_RX/NET_TX runtime/frequency stats; risks/study notes: `SUBSTR(t.name, 13, 1)` only captures single-digit CPU ids, several scalar rate computations can return `NULL` or divide by empty totals, and short intervals are forcibly clamped to 10 ms.

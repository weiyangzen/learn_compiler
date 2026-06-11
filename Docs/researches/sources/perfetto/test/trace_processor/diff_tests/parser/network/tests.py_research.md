# Research: sources/perfetto/test/trace_processor/diff_tests/parser/network/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/network/tests.py`
Network parser suite for RX/TX counters, TCP state slices, retransmits, GRO slices, and `kfree_skb` protocol decoding. Important tables are `counter`, `counter_track`, `slice`, `track`, and args extracted from ftrace-derived rows. It integrates multiple kernel event parsers into stable SQL-visible track naming like `* Received KB`, `TCP stream#*`, `Napi Gro Cpu *`, and `Kfree Skb IP Prot`. Risks include track-name string stability, protocol mapping assumptions, and duration synthesis for stateful events like `inet_sock_set_state`. Study note: the tests show which network events are modeled as counters vs slices.

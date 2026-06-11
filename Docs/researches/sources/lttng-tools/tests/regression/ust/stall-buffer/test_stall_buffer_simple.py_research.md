# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_simple.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/test_stall_buffer_simple.py`
Purpose: targeted stalled-buffer scenarios with explicit expectations for events, discarded events, packets, and discarded packets. It validates specific fast-path and slow-path ring-buffer crash points against trace statistics.
Study notes: `run_simple_scenario`, `fast_path_scenarios`, and `slow_path_scenarios` encode the behavioral spec, with one multi-producer schedule included for a high-throughput corner case. Risk is that expectations are tightly tied to current ring-buffer internals; internal algorithm changes can require mass expectation updates.

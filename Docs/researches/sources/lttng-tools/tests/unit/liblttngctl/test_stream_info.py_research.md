# Research: sources/lttng-tools/tests/unit/liblttngctl/test_stream_info.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/liblttngctl/test_stream_info.py`
Purpose: exhaustive ctypes test matrix for data-stream info retrieval APIs across per-UID/per-PID sharing and per-CPU/per-channel allocation policies. It validates set/list accessors, UID/PID/bitness/cpu-id getters, and memory-usage queries.
Study notes: key helpers are `get_sets`, `get_set_ptr`, and `get_stream_info`; globals `current_buffer_sharing_policy` and `current_buffer_allocation_policy` drive expected status semantics. Risks: large combinatorial runtime, strong assumptions that index `0` exists/is representative, and dependence on a live app staying around so streams remain allocated.

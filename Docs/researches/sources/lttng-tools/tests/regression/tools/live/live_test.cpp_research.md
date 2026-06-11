# Research: sources/lttng-tools/tests/regression/tools/live/live_test.cpp

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/live/live_test.cpp`
- Purpose: low-level protocol test for the lttng-live relay/viewer ABI over TCP.
- Important symbols: `connect_viewer()`, `establish_connection()`, `list_sessions()`, `create_viewer_session()`, `attach_session()`, `get_metadata()`, `get_next_index()`, `get_data_packet()`, and `detach_viewer_session()`.
- Dependencies: `lttng-viewer-abi.hpp`, endian helpers, sockets, TAP, and relayd running on port `5344`.
- Integration role: directly exercises viewer protocol framing, reply parsing, metadata retrieval, stream enumeration, and packet fetch without going through Babeltrace.
- Risks: global mutable session state, hard-coded port, IPv4-only connection hints, and mixed-width formatting (`%d` for 64-bit-derived values) make it brittle; retry loops are simple and can still fail on timing.
- Study note: `list_sessions()` explicitly targets protocol 2.15 variable-length session records.

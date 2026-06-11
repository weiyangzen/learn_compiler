# Research: sources/lttng-tools/tests/unit/liblttngctl/test_session_trace_format.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/unit/liblttngctl/test_session_trace_format.py`
Purpose: tests session trace-format APIs: descriptor setter validation, session creation with explicit formats, and querying created sessions for their stored format. It covers default, CTF 1.8, and CTF 2.
Study notes: dependencies are the generated ctypes bindings and manual `free()` from libc for `lttng_list_sessions()` results. Risks: the test assumes `session_list[0]` is the newly created session and does not isolate by name, which can misbehave if other sessions exist.

# Research: sources/lttng-tools/tests/regression/ust/test_no_event_timestamps.py

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/test_no_event_timestamps.py`
Purpose: checks that empty UST packet headers still produce meaningful begin/end timestamps, allowing inference that no events occurred during the interval. It also validates there were zero received/discarded events.
Study notes: it reads raw stream files directly at hard-coded offsets 32 and 40 for 8-byte timestamps, gated to `x86_64` 64-bit systems. Main risk is ABI sensitivity: packet-header layout or trace-format changes would invalidate the fixed offsets.

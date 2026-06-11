# Research: sources/lttng-tools/tests/regression/ust/blob-type/test_blob_type.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/blob-type/test_blob_type.py`
- Purpose: validates UST blob field support and media-type annotations in both CTF 1.8 and CTF 2.
- Important symbols: `expected_events` describes per-event field names and expected payload representation differences between `ctf1` and `ctf2`; `validate_trace()` counts events and matches field contents; `validate_metadata()` regex-matches metadata comments/JSON.
- Dependencies/integration: uses `bt2` trace iteration and metadata queries, the in-tree `gen-ust-events` application, and `lttngtest` session handling with explicit `trace_format`.
- Risks/study notes: it compares stringified field values, which is pragmatic but somewhat representation-sensitive. The metadata checks are deliberately format-specific: comments in CTF 1.8 versus JSON `media-type` properties in CTF 2.

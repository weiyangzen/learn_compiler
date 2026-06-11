# Research: sources/perfetto/test/trace_processor/diff_tests/parser/gecko/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/gecko/tests.py`
Purpose: validates Gecko/Firefox profile import into the shared CPU profiling tables, including preprocessed format, simpleperf-as-Gecko format, shared resources, and marker phases. Important schema is `cpu_profiling_summary_tree`, `cpu_profile_stack_sample`, and thread joins; the hand-written marker test also checks category resolution and flattening of JSON `data.*` payload into slice args. Dependencies are JSON/JSON.GZ fixtures and the `stacks.cpu_profiling` module. Study note: marker timestamps are expressed in floating milliseconds in the source JSON and asserted as nanoseconds in SQL output.

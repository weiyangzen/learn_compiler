# Research: sources/lttng-tools/tests/regression/tools/save-load/test_save_load.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/save-load/test_save_load.py`
- Purpose: Python regression suite for session save/load persistence across UST, kernel, and agent domains, including rules, filters, wildcard exclusions, trackers, log levels, kprobes/functions, and syscall handling.
- Important symbols: `_find_session_by_name()` and `_find_recording_rule()` are generic helpers; each `test_*` follows create -> configure -> `save_sessions()` -> destroy -> `load_sessions()` -> revalidate; `run_test()` centralizes TAP reporting and exception capture.
- Dependencies/integration: depends heavily on in-tree `lttngtest` and `lttngtest.lttngctl` abstractions, `TracingDomain` enums, typed event-rule classes, and test-environment features like `kernel_module()`, dummy user/group creation, and destructive-test gating.
- Risks/study notes: equality semantics of rule objects are crucial, especially for reconstructed filters/log levels; syscall verification intentionally matches substrings because save/load may rewrite names with entry/exit suffixes; kernel and destructive coverage is runtime-gated, so some paths may be underexercised in normal CI.

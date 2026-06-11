# Research: sources/lttng-tools/src/bin/lttng/commands/list-wrappers.hpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-wrappers.hpp`
Purpose: large C++ wrapper layer around raw LTTng listing/query APIs, turning C snapshots and opaque handles into sorted RAII value objects used by list-related commands.

Important symbols/configuration:
- Core comparison helper: `internal::compare_c_string_views`.
- Instrumentation wrappers: `instrumentation_point`, `kernel_tracepoint`, `kernel_syscall`, `tracepoint_field`, `ust_tracepoint`, `java_python_logger`, and their set classes.
- Event-rule wrappers: `event_rule` plus typed views for UST, Java/Python, kprobe, syscall, uprobe; `event_rule_set`.
- Stream/channel wrappers: `data_stream_info`, `data_stream_info_set`, `data_stream_info_sets`, `event_record_channel`, typed channel wrappers, `event_record_channel_set`.
- Tracker wrappers: `process_attr_value`, `process_attr_tracker`.
- Domain/session wrappers: `domain`, typed domain views, `domain_set`, `rotation_schedule`, `rotation_schedule_set`, `snapshot_output`, `session`, `session_list`.
- Most owning wrappers manage raw allocations/handles in destructors and expose STL-style iterators.

Dependencies:
- Raw LTTng control APIs from `lttng/lttng.h` and related headers.
- `common/string-utils/c-string-view.hpp`, `common/make-unique-wrapper.hpp`, `vendor/optional.hpp`.
- External helpers like `get_cmdline_by_pid()`.

Integration role:
- Provides the abstraction layer consumed by `list-human.cpp` and `list-mi.cpp`.
- Encapsulates lifetime, sorting, API calls, and typed accessors so presentation code stays high-level.

Risks:
- Many wrappers expose non-owning views into owned buffers/handles; copying values out of wrapper lifetimes would be dangerous if callers stored raw views.
- Ordering semantics are custom and sometimes partial/equivalence-based (`domain`, `rotation_schedule`); this is acceptable for sets only if “duplicate” cases are intentionally equivalent.
- Exception throwing inside simple-looking accessors means callers must treat getters as fallible.
- `event_rule::operator<` assumes tracepoint comparison through `as_ust_tracepoint()` even for Java/Python tracepoint-like rules; safe only because compared fields come from common base layout.
- `data_stream_info::operator<` orders on optional CPU IDs; behavior depends on `optional` ordering semantics.

Study notes:
- This file is the key to understanding the new list implementation.
- “Snapshot” is the governing model: constructors issue LTTng queries immediately and capture result arrays/handles for later iteration.
- Wrapper classes are intentionally thin adapters around ABI structs, not domain-independent models.

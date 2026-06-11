# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-utils.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-utils.hpp`
- Purpose: declares the shared token-index table and formatter support for accounting status codes.
- Important symbols: `tracer_token_index_table`, `error_accounting_status_str()`, and `fmt::formatter<event_notifier_error_accounting_status>`.
- Dependencies: shared accounting status enum, formatting helpers, optional, mutex, unordered_map/vector.
- Integration role: common utility surface used by both domain backends and logging sites.
- Risks: thread safety is internal to the table, but higher-level composition with backend global state still requires external locking.
- Study notes: the comments precisely describe the allocation policy and are worth trusting over inference.

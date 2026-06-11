# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-utils.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-utils.cpp`
- Purpose: implements reusable tracer-token index allocation and status-to-string conversion.
- Important symbols: `tracer_token_index_table::{lookup, allocate, release}` with internal mutex/high-water/free-list policy; destructor warns if indices are still leased; `error_accounting_status_str()` is the canonical stringifier.
- Dependencies: optional, mutex, containers, logging, and the public status enum.
- Integration role: shared by both kernel and UST accounting backends to keep token-index management consistent.
- Risks: `allocate()` does not check for duplicate token insertion before `emplace`, so callers are expected to `lookup()` first as all visible users do.
- Study notes: this is a compact standalone utility; understand it before reading the more stateful backend files.

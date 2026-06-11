# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting.cpp`
- Purpose: domain-agnostic dispatcher for event-notifier error accounting lifecycle and queries.
- Important symbols: `event_notifier_error_accounting_init/fini`, kernel notifier-group registration, and switch-based dispatch on `lttng_trigger_get_underlying_domain_type_restriction()`.
- Dependencies: both backend headers plus trigger internals.
- Integration role: this is the only file most higher layers need; it hides kernel-vs-UST backend differences.
- Risks: unsupported domain types `abort()`, so callers must pre-validate trigger domains; init unwinds kernel backend if UST init fails.
- Study notes: simple but important for understanding where domain branching occurs.

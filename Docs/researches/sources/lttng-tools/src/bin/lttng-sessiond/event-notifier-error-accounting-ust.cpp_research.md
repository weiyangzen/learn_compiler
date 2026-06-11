# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-ust.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-ust.cpp`
- Purpose: UST-domain backend for event-notifier error accounting, with per-UID counter groups shared across apps and aggregated across all registered UIDs.
- Important symbols: `uid_map_groups` plus `registered_event_notifier_count` under `accounting_lock`; `details::uid_entry_reference` is RAII for app attachment to a UID entry; `event_notifier_error_accounting_register_app()` duplicates counter handles into the app and transfers ownership; `register/unregister/get_event_notifier_error_count()` manage tracer-token indices and cross-UID aggregation.
- Dependencies: shared accounting utilities, UST app command socket protocol, UST `map_group`, scope-exit, trigger internals, and libust ABI object handles.
- Integration role: ties sessiond-side error counter state to live UST applications and implements the UST half of the common accounting API.
- Risks: complex lifetime management across heap objects, raw C ABI handles, and app-owned arrays; `registered_event_notifier_count` intentionally pins otherwise-unused UID entries, so leaks or missed unregistrations would retain state; aggregation semantics intentionally ignore trigger owner UID and sum all managed apps.
- Study notes: this file is the richest example of mixed C/C++ RAII modernization in the subset; follow the comments around rollback and ownership transfer carefully.

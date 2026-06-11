# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-event.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-event.hpp`
Declares `app_event`, its map type keyed by configuration pointer, and standalone helpers for enabling/disabling/filtering/exclusions on arbitrary UST objects. Integration role: shared per-app event representation reused by both regular events and event-notifier-style helpers. Study note: mutable local state is intentionally small (`enabled`, `handle`, `obj`) because durable configuration lives in `event_rule_config`.

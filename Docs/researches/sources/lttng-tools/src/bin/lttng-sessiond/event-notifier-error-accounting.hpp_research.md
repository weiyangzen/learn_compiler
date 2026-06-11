# Research: sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting.hpp`
- Purpose: declares the public sessiond-facing error-accounting API and status enum.
- Important symbols: `event_notifier_error_accounting_status` values, init/register/unregister/get-count functions for apps, triggers, and kernel notifier groups.
- Dependencies: `lttng_trigger`, forward declaration of `ust::app`.
- Integration role: common surface consumed by sessiond subsystems that manage triggers and UST app lifecycle.
- Risks: API mixes kernel-only, UST-only, and common operations in one namespace-less C-style surface; misuse relies on caller discipline.
- Study notes: use together with the dispatcher `.cpp` to see which operations are common vs backend-specific.

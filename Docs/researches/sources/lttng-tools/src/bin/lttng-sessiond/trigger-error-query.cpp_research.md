# Research: sources/lttng-tools/src/bin/lttng-sessiond/trigger-error-query.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trigger-error-query.cpp`
Builds trigger-related error query results, mainly condition-side “discarded tracer messages” counters via event-notifier error accounting. Important symbols are `lttng_trigger_condition_add_error_results()` and `lttng_trigger_add_action_error_query_results()`; dependencies include trigger/action/error-query internals and `event_notifier_error_accounting_get_error_count()`. Integration role: plumbs runtime error metrics into the trigger error-query API. Study note: `lttng_trigger_add_error_results()` is currently a no-op stub returning OK.

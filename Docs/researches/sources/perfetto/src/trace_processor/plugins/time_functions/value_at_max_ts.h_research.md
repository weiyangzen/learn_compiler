# Research: sources/perfetto/src/trace_processor/plugins/time_functions/value_at_max_ts.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/time_functions/value_at_max_ts.h`
Purpose: declares the aggregate and its context layout. Important symbols: `kName = "VALUE_AT_MAX_TS"`, `Context` fields for initialization/type/max/value. Integration role: contract for the plugin registration. Risk: context stores only integer or double payloads, matching implementation restrictions.

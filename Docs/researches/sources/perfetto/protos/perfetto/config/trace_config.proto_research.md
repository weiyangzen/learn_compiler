# Research: sources/perfetto/protos/perfetto/config/trace_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/trace_config.proto`
Central top-level tracing session schema; it imports common clock/semantic types, `data_source_config.proto`, and `priority_boost_config.proto`. Important symbols are `BufferConfig`, `DataSource`, `BuiltinDataSource`, `TriggerConfig`, `TraceFilter`, `IncidentReportConfig`, `AndroidReportConfig`, semaphores, file-writing controls, and many compatibility/deprecation fields. This is the main control-plane ABI for Perfetto, so risks cluster around backwards compatibility, Android-version-gated semantics, field proliferation, and config interactions such as deferred start, triggers, clone/snapshot behavior, trace filtering, multi-machine routing, and write/flush modes.

# Research: sources/perfetto/src/protozero/filtering/message_filter_config.h

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter_config.h`
- Purpose: declares the config-loading helper for `TraceConfig::TraceFilter`.
- Important symbol: `LoadMessageFilterConfig(const TraceFilter&, MessageFilter*) -> perfetto::base::Status`.
- Integration role: single entry point for production code that wants trace-config-driven filtering instead of manual rule/bytecode setup.
- Dependencies: `perfetto/base/status.h`, generated trace config, `MessageFilter`.
- Risks: header contract makes caller responsible for optional later `SetFilterRoot()` adjustment.
- Study notes: comment explicitly documents mixed-version support model: v1/v2 base bytecode plus v54 overlay and rule chains.

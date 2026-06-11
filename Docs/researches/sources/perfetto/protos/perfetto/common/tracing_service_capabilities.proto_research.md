# Research: sources/perfetto/protos/perfetto/common/tracing_service_capabilities.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/tracing_service_capabilities.proto`
- Purpose: advertise tracing-service feature support to clients.
- Important symbols: `has_query_capabilities`, repeated `observable_events`, `has_trace_config_output_path`, `has_clone_session`.
- Dependencies: imports `observable_events.proto`.
- Integration role: compatibility negotiation surface for consumer clients talking to old/new services.
- Risks: `has_query_capabilities` is partly a sentinel for “older service returned empty message”, so absence has special meaning.

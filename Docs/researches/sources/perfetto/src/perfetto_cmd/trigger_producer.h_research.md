# Research: sources/perfetto/src/perfetto_cmd/trigger_producer.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/trigger_producer.h`
- Purpose: declaration of trigger-only `Producer`.
- Important symbols: constructor takes `TaskRunner`, completion callback, and borrowed trigger vector; overrides all `Producer` virtuals.
- Dependencies/integration: wraps a `TracingService::ProducerEndpoint` and weak pointer factory to manage async completion.
- Risks/study notes: trigger vector is borrowed, so caller must keep it alive for producer lifetime; interface comments make the intended one-shot nature explicit.

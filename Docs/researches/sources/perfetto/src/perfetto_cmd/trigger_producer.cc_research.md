# Research: sources/perfetto/src/perfetto_cmd/trigger_producer.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/trigger_producer.cc`
- Purpose: producer-side helper that connects to traced and fires triggers.
- Important symbols: constructor connects `ProducerIPCClient`, schedules 10s failure timeout, and stores a one-shot callback guard `issued_callback_`; `OnConnect` calls `ActivateTriggers`.
- Dependencies/integration: implements `Producer` only enough to satisfy IPC handshake; all data-source methods are `PERFETTO_DFATAL` because this producer should never be asked to produce trace data.
- Risks/study notes: success is reported immediately after posting a task following `ActivateTriggers`, not after service acknowledgment that triggers were acted on; disconnect callback is intentionally ignored.

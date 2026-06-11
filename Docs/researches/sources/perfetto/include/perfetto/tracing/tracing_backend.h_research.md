# Research: sources/perfetto/include/perfetto/tracing/tracing_backend.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/tracing_backend.h`
- Purpose: abstract producer/consumer transport interfaces for connecting Perfetto clients to a tracing service.
- Important symbols: `TracingProducerBackend`, `TracingConsumerBackend`, combined `TracingBackend`, `ConnectProducerArgs`, `ConnectConsumerArgs`, `CreateSocketAsync`.
- Dependencies/integration: implemented by in-process, system, custom, and fake backends; passed into `Tracing::Initialize`.
- Risks/study notes: lifetime contracts are explicit: caller-owned `Producer`/`Consumer` and task runners must outlive returned endpoints. `use_producer_provided_smb` and async socket creation are key extension points for startup tracing and sandboxed environments.

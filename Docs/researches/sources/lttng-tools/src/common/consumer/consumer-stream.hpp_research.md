# Research: sources/lttng-tools/src/common/consumer/consumer-stream.hpp

Source group: `group-007329-78d5cb627633`
Grouped report: `Docs/researches/groups/group-007329-78d5cb627633_research.md`

## `sources/lttng-tools/src/common/consumer/consumer-stream.hpp`
- Purpose: declares the public stream-management API used by the consumer subsystem.
- Important symbols/configuration: creation/destruction functions, output/index helpers, metadata helpers, `consumer_stream_open_packet_status`, and reclamation APIs returning `lttng::consumer::memory_reclaim_result`.
- Dependencies: includes `consumer.hpp` and reclaim interfaces; most types are defined elsewhere.
- Integration role: this is the operational surface for stream objects across timer tasks, channel management, and tracer backends.
- Risks: several functions depend on strict lock preconditions documented only in comments; misuse would compile cleanly.
- Study notes: the comments are worth keeping aligned with implementation because many functions are fundamentally concurrency contracts.

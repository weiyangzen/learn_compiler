# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_message_decoder.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_message_decoder.h`
- Purpose: declares ProtoLog decoding data structures and API.
- Important symbols: `ProtoLogLevel`, `DecodedMessage`, `TrackedGroup`, `TrackedMessage`, sentinel tags `kCollisionGroupTag`/`kUnknownGroupTag`.
- Dependencies: trace-storage/context/stats and `FlatHashMap`.
- Integration role: reusable decoder object stored in Winscope context and shared across tokenization/parsing phases.
- Risks: `tracked_groups_` is keyed as `uint64_t` even though `TrackGroup` takes `uint32_t`; harmless widening, but it obscures intended domain.
- Study notes: `param_signature` caches parsed placeholder types so collision resolution avoids reparsing templates on every decode.

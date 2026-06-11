# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_message_decoder.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_message_decoder.cc`
- Purpose: decodes ProtoLog messages from message-id plus typed parameter vectors into rendered text, group tag, log level, and optional source location.
- Important symbols: `tracked_groups_`, `tracked_messages_`; `TrackGroup` handles tag collisions; `TrackMessage` stores candidate message templates plus computed parameter signature; `FormatMessage` implements supported `%` substitutions; `DecodeCollidingMessageIds` resolves or reports message-id collisions.
- Dependencies: `FlatHashMap`, `SmallVector`, stats tracker, string-format helpers.
- Integration role: stateful decoder populated by viewer config and consumed by `ProtoLogParser` for actual log packets.
- Risks: formatter supports a limited specifier set (`%d/%o/%x/%f/%e/%g/%s/%b/%%`); mismatches degrade to sentinel text and stats increments; collisions are heuristically resolved by parameter-type counts/order only.
- Study notes: collision handling is explicit product behavior, not a fatal error path; unresolved collisions are emitted as synthetic warning messages.

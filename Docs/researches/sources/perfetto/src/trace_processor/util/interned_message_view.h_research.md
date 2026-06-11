# Research: sources/perfetto/src/trace_processor/util/interned_message_view.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/interned_message_view.h`
Purpose: caches decoded interned protobuf messages and nested submessages to avoid reparsing trace blobs. Important symbols are `InternedMessageView`, `GetOrCreateDecoder<MessageType>`, `GetOrCreateSubmessageView<MessageType, FieldId>`, the debug-only `PERFETTO_TYPE_IDENTIFIER`, and lazy `decoder_`/`submessages_` storage. Dependencies are `TraceBlobView`, `FlatHashMap`, and generated decoder types; integration role is efficient interning-table access across repeated message lookups. Risks/study notes: type safety is runtime-checked only in debug builds, repeated submessage fields are explicitly unsupported, and cached decoder lifetime is tied to the underlying `TraceBlobView`.

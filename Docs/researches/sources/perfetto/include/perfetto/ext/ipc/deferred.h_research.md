# Research: sources/perfetto/include/perfetto/ext/ipc/deferred.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/deferred.h`
Purpose: async callback wrapper shared between client and host reply paths. Important symbols: `DeferredBase` and typed `Deferred<T>` with `Bind`, `Resolve`, `Reject`, move semantics, and automatic rejection on destruction if unresolved. Dependencies/integration: adapts typed `AsyncResult<T>` to generic `AsyncResult<ProtoMessage>` storage. Risks/study: destructor-based rejection is deliberate to avoid silently lost callbacks; move semantics are central to ownership transfer across generated glue.

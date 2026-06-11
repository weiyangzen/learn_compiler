# Research: sources/perfetto/src/ipc/deferred.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/ipc/deferred.cc`
- Purpose: move-only callback holder for asynchronous IPC results, automatically rejecting unresolved callbacks on destruction.
- Important symbols/config: `DeferredBase::Resolve`, `Reject`, `Bind`, move ctor/assignment, and `Move`; `Resolve` clears the callback only when `has_more()` is false, enabling streaming replies.
- Dependencies/integration: used by IPC service/proxy invocation machinery with `AsyncResult<ProtoMessage>`.
- Risks/study notes: destructor-triggered rejection is a central lifetime guarantee. The class treats missing callbacks as programmer error (`DFATAL`) on `Resolve`, but silent no-op is not allowed.

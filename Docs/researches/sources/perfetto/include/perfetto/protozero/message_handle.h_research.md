# Research: sources/perfetto/include/perfetto/protozero/message_handle.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/message_handle.h`
RAII handle that finalizes protozero messages on scope exit and invalidates access after finalization in DCHECK builds. Important features are move-only semantics, optional `MessageFinalizationListener`, and `TakeStreamWriter()` for low-level takeover. Risks are subtle finalization side effects on move-assignment/reset and the handle becoming unusable once stream ownership is taken.

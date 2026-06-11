# Research: sources/perfetto/include/perfetto/protozero/root_message.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/protozero/root_message.h`
- Purpose: convenience wrapper that gives a `Message`-derived protozero message its own default `MessageArena`.
- Key symbols: `template <typename T> class RootMessage`, constructor calling `T::Reset(nullptr, &root_arena_)`, `Reset(ScatteredStreamWriter*)`.
- Dependencies/integration: sits on top of `message.h` and `message_arena.h`; used by higher-level buffering helpers to hand out root messages without separate arena plumbing.
- Risks/study notes: copy/move are deleted because nested message pointers would become invalid; `Reset` explicitly calls `Message::Reset`, so behavior depends on `T` inheriting correctly from `Message`.

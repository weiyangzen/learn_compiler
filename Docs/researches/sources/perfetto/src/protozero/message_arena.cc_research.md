# Research: sources/perfetto/src/protozero/message_arena.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/message_arena.cc`
Purpose: allocation pool for `Message` objects, optimized for nested-message lifetimes. Important symbols: `MessageArena::NewMessage`, `DeleteLastMessageInternal`, `Block::kCapacity`, ASAN poison/unpoison, and `blocks_` front insertion/removal. Integration/risk notes: allocation is placement-new into arena storage and deallocation is strict LIFO without running destructors, so this code depends on `Message` remaining trivially destructible and on callers deleting in reverse allocation order.

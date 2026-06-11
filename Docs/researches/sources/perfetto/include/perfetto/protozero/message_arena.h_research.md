# Research: sources/perfetto/include/perfetto/protozero/message_arena.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/message_arena.h`
Bump-pointer arena for `protozero::Message` objects, optimized for stack-like nesting patterns. It uses a `forward_list` of fixed-capacity blocks, supports `NewMessage`, LIFO `DeleteLastMessage`, and `Reset` to reclaim all but one block. Main risk is that correctness depends on strict last-allocated/last-freed nesting behavior.

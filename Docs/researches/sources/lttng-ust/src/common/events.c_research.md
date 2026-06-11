# Research: sources/lttng-ust/src/common/events.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/events.c`
Purpose: enum descriptor interning/lookup in a session. `lttng_ust_enum_get_from_desc` hashes `enum_desc->name`, walks the target bucket in `session->priv->enums_ht`, and returns the matching runtime enum object by descriptor pointer identity. Integration role is metadata deduplication/lookup within event/session management. Risk: hash bucket selection is name-based but final equality is descriptor-pointer based, so identical names with distinct descriptor objects are treated as different unless upstream canonicalizes them.

# Research: sources/lttng-ust/src/common/ringbuffer-clients/template.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/template.h`
- Main event-data client template shared by overwrite/discard and per-CPU/per-channel variants.
- Defines packet header format, event header encoding logic (`compact` vs `large`, extended IDs/timestamps), channel-context serialization helpers, client callback table, transport ops, reserve/commit/write/string-copy paths, flush/finalization helpers, and registration boilerplate.
- Key dependencies are `events.h`, ring-buffer frontend/backend APIs, `clock.h`, bitfield helpers, and URCU TLS. `lttng_event_reserve()` bridges event recorder metadata to generic ring-buffer reservations and writes event headers immediately after reserve.
- Risks/study notes: header encoding is tightly coupled to `header_type`, event ID ranges, and timestamp overflow flags; TLS shadow-stack nesting is critical for reentrancy; and a large amount of behavior is compile-time-parameterized by macros from the thin wrapper `.c` files.

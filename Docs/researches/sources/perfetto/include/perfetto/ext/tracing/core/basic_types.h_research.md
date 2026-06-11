# Research: sources/perfetto/include/perfetto/ext/tracing/core/basic_types.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/basic_types.h`
Central typedefs and constants for tracing IDs: sessions, producers, writers, buffers, chunks, packet sequences, machine ids, and timeout defaults. Important ABI helper is `MkProducerAndWriterID`/`GetProducerAndWriterID`, with static assertions tying layout sizes together. Risks are sentinel-heavy semantics (`-1` max ids, special bugreport session id) and comments requiring sync with other ABI fields like `SharedMemoryABI::PageHeader::target_buffer`.

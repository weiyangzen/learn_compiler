# Research: sources/perfetto/src/protozero/message.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/message.cc`
Purpose: core proto writer implementation for `protozero::Message`, including bytes/string append, nested message creation, and finalization. Important logic: `Reset` requires `Message` to stay trivially constructible/destructible; `AppendBytes`/`AppendScatteredBytes` auto-finalize open nested messages; `Finalize` backfills the reserved length field and can compact a 4-byte reserved size down to 1 byte when the nested message stayed in one chunk. Dependencies/integration: relies on `ScatteredStreamWriter`, `MessageArena`, `proto_utils`, and `MessageHandle`; big-endian builds are explicitly unsupported, and correctness depends on callers following the nested-message discipline because only one active child is tracked at a time.

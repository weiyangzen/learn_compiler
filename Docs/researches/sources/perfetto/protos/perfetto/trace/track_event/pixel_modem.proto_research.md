# Research: sources/perfetto/protos/perfetto/trace/track_event/pixel_modem.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/pixel_modem.proto`
Purpose: simple TrackEvent-side schema for Pixel modem insights. Important symbol: `PixelModemEventInsight.detokenized_message`. Integration role: payload definition for modem-specific track-event extensions or related usage. Risks/study: schema is intentionally opaque; the message is just a string wrapper with no typed fields.

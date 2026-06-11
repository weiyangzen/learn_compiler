# Research: sources/perfetto/protos/perfetto/trace/android/pixel_modem_events.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/pixel_modem_events.proto`
Purpose: pigweed-dehydrated Pixel modem event transport plus optional token DB. Key symbols: `PixelModemEvents.events`, delta/absolute `event_time_nanos`, and non-emitted `PixelModemTokenDatabase`. Dependencies: self-contained. Integration role: keeps trace payload compact while allowing later rehydration if the token database is prepended. Risks/study: nth event must align with nth timestamp; first timestamp absolute then deltas, so decoding state matters.

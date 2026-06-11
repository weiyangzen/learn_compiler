# Research: sources/perfetto/protos/third_party/chromium/chrome_track_event.proto

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/chromium/chrome_track_event.proto`
- Purpose: Chromium’s main Perfetto TrackEvent extension schema; it is the dominant typed event surface in this subset.
- Important symbols: hundreds of message/enum types covering browser process model, rendering/navigation state, input latency, graphics pipeline, scheduler state, Android/Windows/Linux/macOS media/rendering diagnostics, WebView startup, APC-related telemetry, and more; final extension carrier is `ChromeTrackEvent`.
- ABI/schema details: `proto2`, package `perfetto.protos`, with `extend TrackEvent` IDs `1000-1082` and `reserved 1045`; many messages/enums include `reserved`, `deprecated`, `Next ID`, and “must be kept in sync” comments that are the real compatibility contract.
- Dependencies: public imports of `track_event.proto`, `debug_annotation.proto`, and `source_location.proto`; many types embed `DebugAnnotation` and recursive/nested Chrome-specific messages.
- Integration role: this is the schema layer that lets Chrome emit strongly-typed Perfetto trace events instead of opaque annotations, spanning browser, renderer, compositor, media, UI, and platform integrations.
- Risks: very high schema-coupling to Chromium internals. Numerous comments say values must mirror external enums/mojom/histogram metadata; drift will corrupt semantic decoding without compilation failures. Deprecated fields remain present for old trace compatibility.
- Study notes: focus first on the `ChromeTrackEvent` extension block and high-value families (`EventLatency`, `ChromeGraphicsPipeline`, `RenderFrameHost`/navigation/site-instance graph, compositor scheduler state). Many nested messages are diagnostic mirrors of internal structs rather than standalone domain models.

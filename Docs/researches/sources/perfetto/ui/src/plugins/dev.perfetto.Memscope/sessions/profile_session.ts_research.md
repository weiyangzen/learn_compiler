# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/sessions/profile_session.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/sessions/profile_session.ts`
Purpose: run a focused heapprofd/java_hprof trace for one process while the live session is active. Important symbols are `ProfileSession`, `ProfileState`, polling constants, and `buildProcessProfileConfig(pid)` which provisions three buffers and both native+Java heap data sources with 10s continuous dumps. Dependencies: protobuf trace config types, ADB/websocket tracing session abstractions, and `TracedWebsocketTarget`. Integration role: `LiveSession` starts/cancels/stops this session and exposes a lightweight `ProfileView` to the dashboard. Risks/study notes: `cancel()` marks state as `'error'` even for user-initiated cancellation, so UI semantics intentionally conflate cancellation with non-finished termination. Buffer usage polling runs on `setInterval` until stop/cancel; failure handling is driven by underlying session `onSessionUpdate`.

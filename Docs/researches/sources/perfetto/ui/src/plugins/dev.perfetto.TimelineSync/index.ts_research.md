# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TimelineSync/index.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TimelineSync/index.ts`
- Purpose: cross-tab viewport synchronization via `BroadcastChannel`, with manual enable/disable commands and optional URL auto-enable.
- Important symbols: session/client IDs, `DEFAULT_BROADCAST_CHANNEL`, throttle constant, `_initialBoundsForSibling` snapshot map, message types `MSG_ADVERTISE`, `MSG_SESSION_START`, `MSG_SESSION_STOP`, `MSG_SET_VIEWPORT`.
- Dependencies: Mithril, modal/statusbar/button widgets, `TimeSpan`/`HighPrecisionTimeSpan`, DOM `BroadcastChannel`, `requestAnimationFrame`.
- Integration role: each trace tab advertises itself, can host or join a session, and remaps incoming viewports proportionally based on each tab’s initial visible window.
- Risks: `scheduleViewportUpdateMessage` self-reschedules forever while active; disable stops sending by `active` guard but not the RAF loop already queued. Precision mapping assumes nonzero initial window width; `divide(a,b)` has no zero guard. Discovery/session state is per browser profile/channel only.

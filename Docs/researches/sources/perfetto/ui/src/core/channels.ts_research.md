# Research: sources/perfetto/ui/src/core/channels.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/channels.ts`
- Purpose: persists and exposes release-channel selection.
- Important symbols: `DEFAULT_CHANNEL`, `CHANNEL_KEY`, memoized `currentChannel`/`nextChannel`, and helpers `getCurrentChannel`, `getNextChannel`, `channelChanged`, `setChannel`.
- Dependencies/integration: uses `localStorage`; channel is consumed by analytics and likely update UI elsewhere.
- Risks/study notes: `currentChannel` is intentionally sticky for the current session while `nextChannel` affects next reload only.

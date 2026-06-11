# Research: sources/perfetto/ui/src/base/rate_limiters.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/rate_limiters.ts`
Purpose: minimal rate-limiting wrappers. Important symbols: `ratelimit()` schedules at most one delayed call per interval; `debounce()` waits for inactivity. Dependencies/integration: browser timers only. Risks/study notes: wrappers drop arguments and `this`, `ratelimit()` executes delayed trailing-only behavior, and the `inProgess` typo is cosmetic but visible.

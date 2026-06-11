# Research: sources/perfetto/ui/src/components/gpu.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/gpu.ts`
- Purpose: value object for GPU identity/display/sort logic.
- Important symbols: `Gpu`, `displayName`, `maybeMachineLabel()`, `sortOrder`, `toString()`, `MAX_GPUS_PER_MACHINE = 256`.
- Dependencies/integration: uses `maybeMachineLabel()` from public utils to append machine context in multi-machine traces.
- Risks/study notes: `sortOrder` assumes per-machine GPU ids stay within the `256` bucket width; `displayName` uses truthiness, so empty-string names fall back to `GPU <id>`.

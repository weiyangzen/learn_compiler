# Research: sources/perfetto/ui/src/core/in_memory_storage.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/in_memory_storage.ts`
- Purpose: trivial in-memory `Storage` implementation for tests or ephemeral state.
- Important symbols: `InMemoryStorage.load()` and `save()`.
- Dependencies/integration: used by test bootstrapping in `fake_trace_impl.ts`.
- Risks/study notes: `save()` replaces the stored object reference wholesale rather than cloning.

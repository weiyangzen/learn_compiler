# Research: sources/perfetto/ui/src/core/local_storage.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/local_storage.ts`
- Purpose: tiny `Storage` adapter over browser `localStorage`.
- Important symbols/config: `LocalStorage.load()` parses JSON under one key and falls back to `{}` on parse/type failure; `save()` stringifies the whole object.
- Dependencies/integration: used by higher-level managers such as settings storage through the `Storage` interface.
- Risks/study notes: no schema/version handling here; all validation must happen above. Parse failures are silently discarded.

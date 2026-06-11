# Research: sources/perfetto/ui/src/core/initial_page_manager.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/initial_page_manager.ts`
- Purpose: priority-based collector for initial-page route suggestions.
- Important symbols: `Suggestion` shape, `InitialPageManagerImpl.suggest()`, and `getWinner()`.
- Dependencies/integration: relies on `Disposable` cleanup to withdraw suggestions; tie-breaker is earliest registration (`seq`).
- Risks/study notes: uses a `Set<Suggestion>` of object identities, so duplicate route/priority registrations remain distinct until individually disposed.

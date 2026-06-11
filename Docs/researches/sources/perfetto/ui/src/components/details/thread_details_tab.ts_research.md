# Research: sources/perfetto/ui/src/components/details/thread_details_tab.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/details/thread_details_tab.ts`
- Purpose: small Mithril `Tab` wrapper that shows thread metadata in a standard details shell.
- Important symbols: `ThreadDetailsTab`, constructor-built `Details` schema for `thread`, fields for `tid`, `name`, `upid` reference, main-thread flag, start/end timestamps, and `machine_id`.
- Dependencies/integration: relies on generic SQL details widgets (`Details`, `DetailsSchema`) and `DetailsShell`/`GridLayout`/`Section` for layout.
- Risks/study notes: title prefers externally supplied `tid`; otherwise it falls back to `utid`, matching the TODO that the UI still depends on caller-supplied identifiers instead of deriving them from loaded data.

# Research: sources/perfetto/ui/src/public/initial_page.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/initial_page.ts`
- Purpose: trace-scoped API allowing plugins to suggest the first page shown after trace load.
- Important symbols: `InitialPageManager.suggest(route, priority)`.
- Integration role: separates app-scoped page registration from trace-scoped “landing page” choice.
- Risk/study note: priority ordering is numeric and convention-based; ties resolve by first registration.

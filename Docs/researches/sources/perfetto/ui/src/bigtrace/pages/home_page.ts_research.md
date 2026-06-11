# Research: sources/perfetto/ui/src/bigtrace/pages/home_page.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/home_page.ts`
Defines the BigTrace landing page with two canned SQL examples, navigation buttons, and a theme toggle. Important symbols are `LMK_QUERY`, `CPU_TIME_QUERY`, `homeButton()`, `exampleQueryButton()`, and `HomePage`; example buttons stash SQL into global `queryState.initialQuery` then route to the editor. Main risk is use of singleton mutable route/query/theme state rather than URL/state serialization.

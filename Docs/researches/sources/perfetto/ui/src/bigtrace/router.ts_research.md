# Research: sources/perfetto/ui/src/bigtrace/router.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/router.ts`
Tiny hash-based router abstraction replacing `m.route()`. `getCurrentRoute()` parses `#!`, `setRoute()` writes it, and `initRouter()` redraws on `hashchange`. Study note: the comment documents the real reason for the custom router: portal/popup scheduling compatibility.

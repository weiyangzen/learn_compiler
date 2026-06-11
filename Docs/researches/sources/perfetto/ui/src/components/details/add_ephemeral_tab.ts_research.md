# Research: sources/perfetto/ui/src/components/details/add_ephemeral_tab.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/details/add_ephemeral_tab.ts`
Helper to register and immediately show an ephemeral tab on a `Trace` tab manager. `addEphemeralTab()` builds a unique URI with `uuidv4()` and marks the tab `isEphemeral`. Risk is low; it silently no-ops if `trace.tabs` is absent.

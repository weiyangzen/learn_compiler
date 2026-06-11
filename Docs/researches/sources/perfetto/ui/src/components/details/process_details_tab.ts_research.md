# Research: sources/perfetto/ui/src/components/details/process_details_tab.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/details/process_details_tab.ts`
Implements a `Tab` showing process metadata using the generic SQL `Details` widget. `ProcessDetailsTab` constructs a `Details` schema over process fields and renders it in `DetailsShell`/`GridLayout`. Integration is straightforward; study note: the title prefers PID if supplied externally because `Details` does not expose it back.

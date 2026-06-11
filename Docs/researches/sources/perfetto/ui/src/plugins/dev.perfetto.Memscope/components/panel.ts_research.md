# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/panel.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/components/panel.ts`
Purpose: simple Mithril wrapper for a titled content panel. Important symbols are `PanelAttrs` and `Panel`; it renders title, optional subtitle, and children inside the CSS structure expected by `panel.scss`. Dependencies: Mithril and local SCSS only. Integration role: common framing component across Memscope views. Risk/study note: it has no slot for header controls; views needing buttons/filters build panel markup manually instead of using this component.

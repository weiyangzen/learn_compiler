# Research: sources/perfetto/ui/src/widgets/tooltip.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tooltip.scss`
- Purpose: portal and cursor-tooltip styling for tooltip overlays.
- Key styling: `.pf-tooltip-portal` has higher `z-index` than popup portal; `.pf-cursor-tooltip` defines a small non-interactive floating style.
- Integration: `tooltip.ts` actually reuses `.pf-popup` styles for anchored tooltips; `.pf-cursor-tooltip` appears reserved for other tooltip patterns.
- Risks/study notes: coexistence of popup-based and cursor-tooltip classes suggests multiple tooltip styles in the broader codebase.

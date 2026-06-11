# Research: sources/perfetto/ui/src/widgets/tooltip.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/tooltip.ts`
- Purpose: hover-driven anchored tooltip built on `Portal` and Popper.
- Key symbols: `TooltipAttrs` mirrors popup positioning/offset/fit-content options but omits popup-group and controlled-open complexity.
- Dependencies/integration: uses Popper, `Portal`, `PopupPosition`, DOM helpers, and `ExtendedModifiers`; reuses `.pf-popup` and `.pf-popup-arrow` structure/styling.
- Risks/study notes: trigger `onmouseenter`/`onmouseleave` are overwritten, not composed; mounting-container logic appears to have a likely typo/comment mismatch (`closestModal` queries `.pf-overlay-container` instead of a modal class).

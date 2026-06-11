# Research: sources/perfetto/ui/src/widgets/overlay_container.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/overlay_container.ts`
- Purpose: thin wrapper that marks a subtree as an overlay mounting container and can optionally fill vertical space.
- Key symbols: `OverlayContainerAttrs.fillHeight`.
- Dependencies/integration: only depends on Mithril and `classNames`; `Popup` and `Tooltip` search for `.pf-overlay-container` during portal mounting.
- Risks/study notes: no behavior beyond class emission; correctness matters because overlay placement code treats this class as a mounting boundary.

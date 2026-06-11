# Research: sources/perfetto/ui/src/widgets/popup.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/popup.scss`
- Purpose: base popup/portal skin, including portal positioning, popup frame, and arrow geometry.
- Key styling/config: `.pf-popup-portal` is absolutely positioned at top of page with `z-index: 10`; `.pf-popup` sets default max width and panel styling; arrow sides are keyed off `data-popper-placement`.
- Integration: shared by `Popup` and reused by `Tooltip`.
- Risks/study notes: top-level `width: 100%` and `top: 0` are explicit hacks to avoid layout judder and zero-width issues; arrow positioning assumes Popper placement attributes.

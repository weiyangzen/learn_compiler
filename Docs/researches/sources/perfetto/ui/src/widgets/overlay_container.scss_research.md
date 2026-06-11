# Research: sources/perfetto/ui/src/widgets/overlay_container.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/overlay_container.scss`
- Purpose: minimal styling hook for overlay hosts.
- Key styling: only modifier is `&--fill-height { height: 100%; }`.
- Integration: used by `Portal`/`Popup`/`Tooltip` mounting logic as a container boundary.
- Risks/study notes: this file exists mainly to create a recognizable `.pf-overlay-container` anchor rather than to provide layout sophistication.

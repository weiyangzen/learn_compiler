# Research: sources/perfetto/ui/src/widgets/portal.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/portal.ts`
- Purpose: generic Mithril portal that mounts children into a detached DOM node outside normal hierarchy.
- Key symbols: `PortalAttrs` lifecycle hooks (`onBeforeContentMount`, `onContentMount`, `onContentUpdate`, `onContentUnmount`) and optional `className`/`style`; `MountOptions.container` selects mount target.
- Dependencies/integration: foundational primitive for `Popup` and `Tooltip`; internally keeps a stable `contentComponent` and swaps its `view` on update.
- Risks/study notes: portal content updates via `onbeforeupdate` mutation rather than remounting; `Object.assign(this.portalElement.style, attrs.style)` assumes `style` is object-like despite type also permitting string.

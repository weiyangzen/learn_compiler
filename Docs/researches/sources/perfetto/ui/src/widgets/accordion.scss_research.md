# Research: sources/perfetto/ui/src/widgets/accordion.scss

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/widgets/accordion.scss`
- Purpose: Styles a custom accordion built on `<details>/<summary>` with sticky headers, animated disclosure, and focus/hover states.
- Important symbols/config: Classes `.pf-accordion*`; uses `position: sticky`, `&::details-content`, `interpolate-size: allow-keywords`, transform-based toggle rotation, and theme vars like `--pf-color-background-secondary`.
- Dependencies/integration/risk: Depends on modern CSS features and browser support for `::details-content`/`interpolate-size`; likely chosen for native semantics but animation behavior may vary cross-browser.

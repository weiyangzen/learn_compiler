# Research: sources/perfetto/ui/src/assets/theme.scss

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/theme.scss`
- Purpose: shared Sass token/mixin library for theme-adjacent concerns such as radii, shadows, transitions, focus rings, and interactive surface colors.
- Important symbols/config: `$border-radius`, `$border-radius-large`, `$anim-timing`, `$box-shadow-*`; mixins `focus`, `transition`, `material-icon`; functions `color-hover-surface`, `color-active-surface`, plus deprecated `color_hover`/`color_active`.
- Dependencies/integration: imports `typefaces`; expects runtime CSS custom properties like `--pf-color-accent` and `--pf-color-interactive-base` to be defined elsewhere.
- Risks/study notes: `color-mix()` is a modern CSS feature, so browser support policy matters; deprecated helpers remain as compatibility shims and are likely still referenced in older styles.

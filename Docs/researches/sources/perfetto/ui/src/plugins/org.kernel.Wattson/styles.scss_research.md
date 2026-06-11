# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/styles.scss

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/styles.scss`
- Purpose: minimal styling for Wattson warning UI.
- Important selectors: `.pf-wattson-warning` and `.pf-wattson-warning__list`; imports shared theme variables.
- Integration role: used by `createCpuWarnings` to render trace-config and idle-counter warnings with danger coloring.
- Risk/study note: very small surface; styling depends on class names emitted from warning helper code.

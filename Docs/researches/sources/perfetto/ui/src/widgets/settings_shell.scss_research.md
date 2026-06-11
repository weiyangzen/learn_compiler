# Research: sources/perfetto/ui/src/widgets/settings_shell.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/settings_shell.scss`
- Purpose: layout and presentation for a settings page shell plus individual settings cards.
- Key styling/config: sticky header with `--stuck` shadow, centered content width constraints, uppercase title; cards use CSS-grid and intent-colored left borders; focused cards animate highlight.
- Integration: tightly paired with `SettingsShell` and `SettingsCard`.
- Risks/study notes: sticky header depends on page/container scrolling behavior; focused-card highlight is transient CSS-only feedback.

# Research: sources/perfetto/ui/src/frontend/topbar.scss

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/topbar.scss`
- Purpose: styles the topbar and omnibox, including command/prompt/message/query variants and dropdown.
- Key symbols/config: `.pf-topbar`, `.pf-omnibox`, variant modifiers like `--command-mode`, `--message-mode`, dropdown row highlighting, stepthrough controls.
- Dependencies/integration: tightly coupled to `Topbar`/`Omnibox` markup and theme mixins/variables.
- Risks/study notes: idle detection explicitly checks `.pf-omnibox--message-mode`; highlighted dropdown rows recolor chips for contrast.

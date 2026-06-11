# Research: sources/perfetto/ui/src/widgets/multiselect.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/multiselect.scss`
- Purpose: styling for a multiselect panel, generic scrollable list, search bar, sticky header, and fixed-size panel behavior.
- Key symbols/config: `.pf-list`, `.pf-multi-select-fixed-size`, `.pf-multiselect-panel`, `.pf-multiselect-header`, `.pf-multiselect-container`.
- Dependencies/integration: only SCSS is shown here, so integration is through class-name contracts with an unseen TS component.
- Risks/study: without the companion implementation, only layout intent is visible; sticky header behavior depends on being inside a scrollable ancestor rendered by the missing component.

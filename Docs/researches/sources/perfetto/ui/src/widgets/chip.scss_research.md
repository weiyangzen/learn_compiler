# Research: sources/perfetto/ui/src/widgets/chip.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/chip.scss`
- Purpose: chip/tag styling with intent tinting, optional icon, compact mode, and embedded remove button spacing.
- Key symbols/config: `color-theme` mixin, `.pf-chip__label`, `.pf-chip__icon`, `.pf-chip--rounded`, and compact adjustments.
- Dependencies/integration: matches `Chip` markup; reuses button styles for embedded remove action.
- Risks/study: chip width handling relies on text overflow in `.pf-chip__label`; embedded `.pf-button` spacing assumes the remove control uses that class directly.

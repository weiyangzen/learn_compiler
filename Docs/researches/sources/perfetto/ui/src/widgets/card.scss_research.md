# Research: sources/perfetto/ui/src/widgets/card.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/card.scss`
- Purpose: card and stacked-card styling with optional interactive hover behavior.
- Key symbols/config: `@layer pf-widgets`, `.pf-card`, `.pf-card-stack`, and horizontal modifier `.pf-card-stack--horizontal`; stack removes inner card borders/shadows and adds shared container border/shadow.
- Dependencies/integration: expects `pf-interactive` class from `card.ts`; theme tokens provide shadow/radius.
- Risks/study: card stack hover behavior is different from standalone interactive cards, replacing shadow emphasis with background change.

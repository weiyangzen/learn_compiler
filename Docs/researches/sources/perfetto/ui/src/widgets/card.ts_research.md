# Research: sources/perfetto/ui/src/widgets/card.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/card.ts`
- Purpose: simple card container and card stack layout components.
- Key symbols: `CardAttrs.interactive`, `Card.view()` applying `pf-interactive`, `CardStackAttrs.direction`, and `CardStack.view()` using `.pf-card-stack--horizontal` when needed.
- Dependencies/integration: imports `classNames`, `HTMLAttrs`, and `card.scss`.
- Risks/study: `Card` uses `class` rather than `className` on the vnode attrs, which Mithril accepts but differs from most sibling components.

# Research: sources/perfetto/ui/src/widgets/callout.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/callout.ts`
- Purpose: callout component for inline notices, optionally dismissible.
- Key symbols: `CalloutAttrs` adds `icon`, `intent`, `dismissible`, `onDismiss`; `Callout.view()` renders optional `Icon`, content span, and compact `Button` with `close` icon.
- Dependencies/integration: uses `classForIntent`, `classNames`, `Button`, `Icon`, and `callout.scss`.
- Risks/study: `dismissible` only renders the button; actual visibility/removal is external via `onDismiss`.

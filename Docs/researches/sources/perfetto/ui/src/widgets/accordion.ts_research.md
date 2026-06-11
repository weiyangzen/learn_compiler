# Research: sources/perfetto/ui/src/widgets/accordion.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/accordion.ts`
- Purpose: Mithril accordion primitives built on native `<details>/<summary>`, with optional single-open grouping.
- Key symbols: `Accordion` creates a shared `name` via `shortUuid()` when `multi` is false and passes it through `createContext`; `AccordionSection` owns `isOpen`, updates it from `ontoggle`, and gates hidden body content with `Gate` to avoid rendering closed sections.
- Dependencies/integration: imports `Icon`, `Gate`, and Mithril context helpers; styles are provided by `accordion.scss`.
- Risks/study: `defaultOpen` is only read in the constructor, so later attr changes do not resync state; `onupdate` explicitly strips `name="null"` because Mithril clears attributes via property assignment.

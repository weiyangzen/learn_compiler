# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/accordion_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/accordion_demo.ts`
- Purpose: demo page for `Accordion`/`AccordionSection`, showing multi-section collapse/expand behavior and the `defaultOpen` option.
- Important symbols/config: `renderAccordion()`, `renderWidgetShowcase`, per-section `summary`, `defaultOpen`, and a keyed `Accordion` (`key: defaultOpen ? 'open' : 'closed'`) to force remount when the option flips.
- Dependencies/integration: Mithril view code only; depends on `../../../widgets/accordion` and the widgets-page showcase harness.
- Risks/study notes: intro text says each section manages its own `<details>` state; the remount key suggests `defaultOpen` is only applied at construction time, not as a live controlled prop.

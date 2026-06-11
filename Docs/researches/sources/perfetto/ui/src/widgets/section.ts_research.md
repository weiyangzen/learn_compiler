# Research: sources/perfetto/ui/src/widgets/section.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/section.ts`
- Purpose: semantic content section with title and optional subtitle.
- Key symbols: `SectionAttrs` extends HTML attrs except native `title`, replacing it with required display `title` and optional `subtitle`.
- Dependencies/integration: straightforward Mithril wrapper over `section.pf-section`.
- Risks/study notes: string titles are wrapped in `h1`, so embedding many sections could create heading-level noise if consumers do not manage document semantics.

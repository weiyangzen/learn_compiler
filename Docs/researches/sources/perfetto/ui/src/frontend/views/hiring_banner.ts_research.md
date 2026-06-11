# Research: sources/perfetto/ui/src/frontend/views/hiring_banner.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/views/hiring_banner.ts`
- Purpose: optional sidebar ribbon linking to hiring roles.
- Key symbols: `HIRING_BANNER_FLAG`, `shouldShowHiringBanner(app)`, `HiringBanner`.
- Dependencies/integration: shown from `Sidebar` only for internal users with feature flag enabled.
- Risks/study notes: hardcoded `http://go/...` link is internal-only by design.

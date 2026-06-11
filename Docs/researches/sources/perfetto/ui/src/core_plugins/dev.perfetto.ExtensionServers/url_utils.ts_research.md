# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/url_utils.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/url_utils.ts`
- Purpose: small helper layer for comparing, displaying, normalizing, and path-joining extension server locations.
- Important symbols/config: `sameServerLocation()`, `makeDisplayUrl()`, `joinPath()`, `normalizeHttpsUrl()`.
- Dependencies/integration/risks: used across settings UI, shared-link dedupe, embedder dedupe, and fetch request construction. Risk: equality for HTTPS servers is raw-string based, so logically equivalent URLs with different normalization may compare unequal unless callers normalize first.

# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/url_utils_unittest.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.ExtensionServers/url_utils_unittest.ts`
- Purpose: tests display formatting behavior for GitHub and HTTPS server locations.
- Important symbols/config: covers root/non-root GitHub paths and protocol stripping for HTTPS URLs.
- Dependencies/integration/risks: only covers `makeDisplayUrl`; no direct tests for `sameServerLocation`, `joinPath`, or `normalizeHttpsUrl`.

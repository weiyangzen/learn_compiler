# Research: sources/perfetto/ui/src/test/local_cache_key.test.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/test/local_cache_key.test.ts`
- Purpose: Confirms opening traces by URL generates distinct `local_cache_key` values and allows navigating back to a cached trace with confirmation.
- Important symbols/config: Uses direct `navigate` calls, regex extraction from `page.url()`, and `expect(cacheKey1).not.toEqual(cacheKey2)`.
- Dependencies/integration/risk: Covers URL/router/local-cache coordination rather than just rendering; fragile around URL format, cache-key encoding, and primary-button selector `.pf-button.pf-intent-primary`.

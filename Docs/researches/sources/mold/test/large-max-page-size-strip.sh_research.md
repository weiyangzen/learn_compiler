# Research: sources/mold/test/large-max-page-size-strip.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/large-max-page-size-strip.sh`
Purpose: checks outputs using a large max page size remain strip-able and runnable. Important symbols/config: PIE linked with `-zmax-page-size=0x200000`, then stripped. Dependencies/integration: combines layout flag with post-link binary-tooling compatibility. Risks/study notes: ARM32 strip is skipped due to tool crashes.

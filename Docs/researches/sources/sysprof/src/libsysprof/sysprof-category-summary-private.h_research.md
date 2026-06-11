# Research: sources/sysprof/src/libsysprof/sysprof-category-summary-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-category-summary-private.h`
- Purpose: private struct definition for category summary objects.
- Important symbols/config: stores category, raw count, and total count used for fraction calculation.
- Dependencies/integration: populated by `sysprof_callgraph_frame_summarize_async()`.
- Risks/study notes: layout is private but directly mutated by internal builders rather than setter APIs.

# Research: sources/mold/test/gnu-retain.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gnu-retain.sh`
Purpose: validates `__attribute__((retain))` sections survive `-gc-sections`. Important symbols/config: retained `foo`, ordinary `bar`, `main`; object is first inspected for `AXR` section flags to confirm compiler support. Dependencies/integration: tests SHF_GNU_RETAIN honoring. Risks/study notes: guarded for older GCCs and PPC64 oddities.

# Research: sources/mold/test/glibc-2.22-bug.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/glibc-2.22-bug.sh`
Purpose: verifies `.rela.dyn` and `.rela.plt` remain contiguous to avoid an old glibc loader crash. Important symbols/config: simple shared object; `readelf -W --sections` must show `.rela?.plt` immediately after `.rela?.dyn`. Dependencies/integration: layout regression tied to historical loader behavior. Risks/study notes: comments document the exact glibc-era compatibility reason.

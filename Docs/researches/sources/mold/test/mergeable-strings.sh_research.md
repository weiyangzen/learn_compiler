# Research: sources/mold/test/mergeable-strings.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/mergeable-strings.sh`
Purpose: tests linker string merging across translation units for several string encodings, but only if the system default linker already supports it. Important symbols/config: compares pointer equality for narrow, wide, UTF-16, UTF-32 strings across two objects. Dependencies/integration: runtime pointer-identity check; second stage uses mold only if control linker succeeds. Risks/study notes: intentionally conditional because merging is treated as optional feature.

# Research: sources/mold/test/depaudit.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/depaudit.sh`
Purpose: tests emission of dependency-audit dynamic tags. Important symbols/config: baseline executable has no audit tag; `--depaudit=libdepaudit.so` emits one; combining `--depaudit=foo` with `-P,bar` yields `foo:bar`. Dependencies/integration: uses `readelf --dynamic`; validates DT_DEPAUDIT string formatting. Risks/study notes: purely ELF metadata, no runtime auditing performed.

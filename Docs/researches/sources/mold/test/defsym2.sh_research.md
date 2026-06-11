# Research: sources/mold/test/defsym2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/defsym2.sh`
Purpose: confirms `-defsym=bar=foo` exports an alias in a shared object. Important symbols/config: one `foo` definition, shared link, `nm -D` must show `bar`. Dependencies/integration: simple dynsym alias regression. Risks/study notes: does not inspect binding/type details, only presence.

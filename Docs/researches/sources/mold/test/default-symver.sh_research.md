# Research: sources/mold/test/default-symver.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/default-symver.sh`
Purpose: validates `-default-symver` default version naming, with and without `--soname`. Important symbols/config: `foo` in a shared object; expected symbol versions are `@@b.so` then `@@bar`. Dependencies/integration: uses `readelf --dyn-syms`; covers interaction between output basename and DT_SONAME. Risks/study notes: regression target is version-name source selection.

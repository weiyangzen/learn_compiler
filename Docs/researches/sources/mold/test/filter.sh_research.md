# Research: sources/mold/test/filter.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/filter.sh`
Purpose: verifies `--filter`/`-F` emit ELF filter library tags in a shared object. Important symbols/config: `readelf --dynamic` must show `Filter library: [foo]` and `[bar]`. Dependencies/integration: metadata-only test for rarely used DT_FILTER/DT_AUXILIARY-style features. Risks/study notes: no runtime filtering behavior exercised.

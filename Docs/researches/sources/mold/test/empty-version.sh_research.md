# Research: sources/mold/test/empty-version.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/empty-version.sh`
Purpose: tests `.symver` with empty version names (`@` and `@@`). Important symbols/config: `foo1` aliased as `bar1@`, `foo2` as `bar2@@`; shared object dynsym should contain both. Dependencies/integration: unusual symbol-version edge case. Risks/study notes: empty-version forms are rare and easy to mishandle in parsers/serializers.
